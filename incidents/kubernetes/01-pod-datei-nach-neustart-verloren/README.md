
# Incident 01: Datei nach Pod-Austausch verloren

- **Topic:** Kubernetes / Storage
- **Status:** Resolved
- **Difficulty:** Intermediate
- **Concepts:** emptyDir, PersistentVolumeClaim (PVC), Deployment, volumeMounts

## 1. Symptom

Eine Datei war nach dem Austausch eines Pods nicht mehr vorhanden.

## 2. Known facts

- Ein PersistentVolumeClaim (PVC) war definiert.
- Das Deployment verwendete offenbar `emptyDir` als Volume.
- Nach dem Pod-Austausch fehlte die erwartete Datei.
- Die Konfiguration wurde später korrigiert und das Problem war behoben.

## 3. Missing information

- Welches Volume war tatsächlich im Deployment referenziert?
- Welcher Mount-Pfad wurde im Container verwendet?
- War die Datei vor dem Pod-Austausch am erwarteten Pfad vorhanden?
- War der PVC gebunden und verfügbar?

## 4. Hypothesis

Das Deployment verwendete `emptyDir` statt des vorhandenen PVC.

`emptyDir` ist an den Lebenszyklus eines Pods gebunden.
Wird der Pod entfernt, gehen die darin gespeicherten Daten verloren.

Ein PVC muss explizit vom Pod verwendet werden, damit der
Container auf den angeforderten persistenten Speicher zugreift.

## 5. Verification

Deployment und Storage-Konfiguration prüfen:

```bash
kubectl get pods
kubectl get pvc
kubectl describe pvc storage-incident-pvc
kubectl get deployment storage-incident-app -o yaml
```

Dabei insbesondere kontrollieren:

- `spec.template.spec.volumes`
- `persistentVolumeClaim.claimName`
- `spec.template.spec.containers[].volumeMounts`

## 6. Result

Die Volume-Konfiguration wurde überprüft und korrigiert.
Nach der Änderung funktionierte die Speicherung wie erwartet.

## 7. Root cause

Das Deployment referenzierte nicht das vorgesehene PVC,
sondern verwendete `emptyDir`.

## 8. Resolution

Das Volume im Deployment wurde auf den vorhandenen PVC umgestellt:

```yaml
volumes:
  - name: app-storage
    persistentVolumeClaim:
      claimName: storage-incident-pvc
```

Der zugehörige Container benötigt außerdem einen passenden
`volumeMount`, dessen `name` auf `app-storage` verweist
und dessen `mountPath` zum Speicherort der Anwendung passt.

## 9. Prevention

- Storage-Konfiguration im Deployment prüfen.
- PVC-Status vor dem Test kontrollieren.
- Nach einem Pod-Austausch prüfen, ob die erwarteten Daten
  weiterhin vorhanden sind.
- Bei kritischen Daten zusätzlich Backup und Restore testen.

## 10. Lessons learned

Ein PVC allein reicht nicht aus. Das Deployment muss ihn
unter `spec.volumes` referenzieren und über `volumeMounts`
in den Container einbinden.

`emptyDir` und persistenter Speicher erfüllen unterschiedliche
Zwecke. Die passende Wahl hängt vom gewünschten Datenlebenszyklus ab.

## Related concepts

- Kubernetes Volumes
- PersistentVolume (PV)
- PersistentVolumeClaim (PVC)
- Deployment und Pod-Lebenszyklus

## YAML comparison: Before vs. After

The original faulty deployment configuration is reconstructed
from the known root cause. It is not the original file.

### Before

The Deployment used `emptyDir` for the `app-data` volume.

- The volume was tied to the Pod lifecycle.
- Data stored there was lost when the Pod was replaced.

See: `before/deployment.yaml`

### After

The Deployment references the existing PVC `storage-incident-pvc`.

- Kubernetes connects the Pod volume to the PVC.
- The container mounts the volume at `/usr/share/nginx/html/data`.
- Data can persist across Pod replacement, provided the underlying
  storage remains available and is correctly configured.

See: `after/deployment.yaml`

### PVC configuration

The PVC configuration is identical in `before/pvc.yaml` and
`after/pvc.yaml`. No change to the PVC itself was established
as part of this incident.

### Verification

The fix was tested successfully in the original learning environment.
For a repeatable test, create a file in the mounted directory,
replace the Pod, and verify that the file is still present.
