# Admission-TLS-Secret Upgrade (kube-prometheus-stack 80.8.0 → 96.11.0)

## Hintergrund
Ab Chart `kube-prometheus-stack` ~92.x ([PR #7373](https://github.com/prometheus-community/helm-charts/pull/7373)) erwartet der Operator das Secret `<release>-<chart>-admission` standardmäßig als `kubernetes.io/tls` mit `ca.crt` / `tls.crt` / `tls.key` und startet mit `--web.cert-file=/cert/tls.crt --web.key-file=/cert/tls.key`.

In diesem Repo ist `prometheusOperator.admissionWebhooks.patch.image.tag` auf `1.7.3` gepinnt (`values.yaml:2927`). `kube-webhook-certgen` unterstützt `--secret-type` erst ab `1.11.0`; das bestehende Secret `prometheus-monitoring-admission` ist `Opaque` mit `ca` / `cert` / `key` und wird beim Sync nicht neu erzeugt ([Issue #6363](https://github.com/prometheus-community/helm-charts/issues/6363)). Der Operator kann `/cert/tls.crt` nicht laden und bleibt im `CrashLoopBackOff`.

## Empfohlene Variante: Secret-Format beibehalten (keine Migration)
`values.yaml` unter `monitoring:` ist entsprechend angepasst:

```yaml
monitoring:
  crds:
    upgradeJob:
      enabled: false
      forceConflicts: false
  prometheusOperator:
    admissionWebhooks:
      patch:
        secretType: ""
        image:
          tag: 1.7.3
```

- `secretType: ""` deaktiviert `--secret-type`; der Chart rendert wieder `--web.cert-file=/cert/cert`, `--web.key-file=/cert/key` und die ServiceMonitor nutzt `ca`.
- `crds.upgradeJob.enabled: false`: Der Helm-Hook-Job des Charts funktioniert unter Argo CD nicht zuverlässig, weil `helm.sh/hook-delete-policy: before-hook-creation,hook-succeeded` auch für ServiceAccount/ClusterRole/ClusterRoleBinding/ConfigMap gilt und Argo CD diese sofort nach dem Anlegen löscht (`Resource /ServiceAccount/prometheus-crds-upgrade is missing, it might have been deleted`). Die CRDs werden daher manuell vor dem Sync aktualisiert.
- Vor dem Sync prüfen: `kubectl -n prometheus get secret prometheus-monitoring-admission -o jsonpath='{.type}{"\n"}{.data | keys}{"\n"}'` → `Opaque`, `[ca cert key]`.

## CRD-Upgrade vor dem Sync
Helm ersetzt `crds/` beim Upgrade nicht; die CRDs müssen für den Operator `v0.96.0` vor dem Argo-CD-Sync aktualisiert werden ([UPGRADE.md](https://github.com/prometheus-community/helm-charts/blob/main/charts/kube-prometheus-stack/UPGRADE.md)). Die CRDs sind größer als das 262-KiB-Limit von `kubectl.kubernetes.io/last-applied-configuration`, daher zwingend `--server-side` und `--force-conflicts` (übernimmt die Feld-Ownership von Helm):

```bash
for crd in alertmanagerconfigs alertmanagers podmonitors probes prometheusagents \
           prometheuses prometheusrules scrapeconfigs servicemonitors thanosrulers; do
  kubectl apply --server-side --force-conflicts -f \
    "https://raw.githubusercontent.com/prometheus-operator/prometheus-operator/v0.96.0/example/prometheus-operator-crd/monitoring.coreos.com_${crd}.yaml"
done
```

Alternativ lokal nach `helm dependency update .` aus `charts/kube-prometheus-stack/charts/crds/crds/*.yaml`. Für die Argo-CD-Application `ServerSideApply=true` aktivieren.

## Metrik-Daten auf PVC migrieren (vor dem Chart-Upgrade)
`monitoring.prometheus.prometheusSpec.storageSpec` war zunächst `{}` → Prometheus nutzte `emptyDir`; die TSDB ging bei jedem Pod-/StatefulSet-Neustart verloren. Jetzt sind `storageSpec.volumeClaimTemplate` (`60Gi`, Default-StorageClass) und `persistentVolumeClaimRetentionPolicy` (`whenDeleted: Retain`, `whenScaled: Retain`) gesetzt.

**Reihenfolge ist kritisch:** `spec.volumeClaimTemplates` ist unveränderlich. Wird der Sync mit dem neuen `storageSpec` zuerst ausgeführt, löscht der Operator das StatefulSet und der alte `emptyDir`-Pod wird beendet — die Daten sind dann weg, bevor sie kopiert werden konnten. `enableAdminApi` ist nicht aktiviert, ein Aktivieren würde denselben Rollout auslösen; ein Admin-API-Snapshot ist daher nicht möglich.

1. **Live-Kopie aus dem noch laufenden alten Pod** (ohne Neustart; WAL-Replay beim Start, die letzten Sekunden/Minuten können fehlen):
   ```bash
   kubectl -n prometheus get pod -l app.kubernetes.io/name=prometheus
   kubectl -n prometheus exec prometheus-prometheus-0 -- sh -c 'ls -la /prometheus; command -v tar'
   ```
   Falls `tar` im Container fehlt, Ephemeral Container nutzen (mountet die Pod-Volumes):
   ```bash
   kubectl -n prometheus debug prometheus-prometheus-0 --image=busybox:1.36 \
     --target=prometheus -- sh -c 'tar -C /prometheus -czf - .' > prometheus-tsdb-backup.tgz
   ```
   Andernfalls `kubectl -n prometheus cp prometheus-prometheus-0:/prometheus prometheus-tsdb-backup -c prometheus`.
   Backup prüfen: `tar -tzf prometheus-tsdb-backup.tgz | head`, `ls -lh prometheus-tsdb-backup.tgz`.
2. **Erst jetzt** die `values.yaml`-Änderung syncen → neues StatefulSet mit initial leerer PVC (Name per `kubectl -n prometheus get pvc` ermitteln, typisch `prometheus-prometheus-db-prometheus-prometheus-0`).
3. **Restore in die PVC** (StatefulSet auf 0 skalieren, PVC bleibt durch `whenScaled: Retain` erhalten):
   ```bash
   kubectl -n prometheus scale statefulset prometheus-prometheus --replicas=0
   ```
   Helper-Pod mit dieser PVC starten, Backup hineinkopieren, entpacken und Besitz auf Prometheus-UID/GID setzen (`values.yaml` `prometheusSpec.securityContext`: `runAsUser: 1000`, `fsGroup: 2000`):
   ```bash
   kubectl -n prometheus cp prometheus-tsdb-backup.tgz prometheus-restore:/tmp/
   kubectl -n prometheus exec prometheus-restore -- sh -c \
     'tar -xzf /tmp/prometheus-tsdb-backup.tgz -C /prometheus && chown -R 1000:2000 /prometheus'
   kubectl -n prometheus delete pod prometheus-restore
   kubectl -n prometheus scale statefulset prometheus-prometheus --replicas=1
   ```
4. **Verifikation**: `kubectl -n prometheus exec prometheus-prometheus-0 -- ls -la /prometheus` und eine Prometheus-Range-Query über den Zeitraum vor der Migration. Danach erst das Chart-Upgrade 80.8.0 → 96.11.0 (CRDs manuell, `secretType: ""`); die PVC bleibt über den Upgrade erhalten.

## Optionale Variante: Migration auf `kubernetes.io/tls`
Nur wenn künftig der Chart-Default übernommen werden soll:

1. `patch.image.tag` auf `1.11.4` setzen (oder Pin entfernen) und `secretType: ""` entfernen.
2. `monitoring.prometheusOperator.admissionWebhooks.patch.annotations` mit `argocd.argoproj.io/hook: PreSync` und `argocd.argoproj.io/hook-delete-policy: HookSucceeded` versehen, damit der create-Job unter Argo CD tatsächlich läuft.
3. Der Job löscht das `Opaque`-Secret und legt es als `kubernetes.io/tls` neu an (bei Upgrades mit `ca.crt`/`tls.crt`/`tls.key` **plus** legacy `ca`/`cert`/`key`).
4. Prüfen: `kubectl -n prometheus get secret prometheus-monitoring-admission -o jsonpath='{.type}{"\n"}{.data | keys}{"\n"}'` und `kubectl -n prometheus get deploy prometheus-monitoring-operator -o jsonpath='{.spec.template.spec.containers[?(@.name=="monitoring")].args}'` → `--web.cert-file=/cert/tls.crt`.
5. Rollback auf Chart < 92.x ist bei migrierten Upgrades möglich, weil die Legacy-Keys erhalten bleiben; bei Neuinstallation mit ≥ 92.x enthält das Secret nur die Standard-Keys und muss vor einem Rollback ersetzt werden.

## Verifikation nach dem Sync
```bash
kubectl -n prometheus rollout status deployment/prometheus-monitoring-operator
kubectl -n prometheus logs deployment/prometheus-monitoring-operator -c monitoring --previous
kubectl -n prometheus get crds -o custom-columns=NAME:.metadata.name,VERSION:.metadata.annotations.operator\.prometheus\.io/version
```

Erwartete Abwesenheit von `open /cert/tls.crt: no such file or directory` bzw. `/status`-RBAC-Fehlern. Begleitend ist in `values.yaml` `prometheus-node-exporter.extraArgs` geleert (Breaking Change 5.x → 6.x: doppelte `collector.filesystem.*`-Flags).
