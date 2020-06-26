<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8">
</head>
<body>
  <div class="mermaid">
    sequenceDiagram

    User->>API: triggers clone task via UI

    API->>Firestore: Empty Platform document created

    API->>Firestore: Decommission flag is set on old platform document

    API->>Firestore: Create deploy cluster task

    loop Poll Firestore
    Cluster Agent->>Cluster Agent: Poll firestore for Tasks
    end

    Firestore->>K8s: Picks up the task
    Note over K8s: Cluster agent</br>creates namespace</br>with platform agent

    Platform Agent->>CloudFlare: Points DNS to maintenance page

    CloudFlare-->>User: Reports platform in maintenance mode

    Platform Agent->>Azure Storage: Platform agent recovers secrets</br>from backup account

    loop Installation
    Platform Agent->>Platform Agent: Preform installation with<br>backup data and secrets
    end

    loop Restoration
    Platform Agent->>Platform Agent: Restore platform<br>to latest backup
    end

    loop Upgrade
    Platform Agent->>Platform Agent: Runs upgrade<br>to re-enable backup
    end

    Platform Agent->>CloudFlare: Remove Maintenance mode

    CloudFlare-->>User: Platform is now active
  </div>

      <ul>
      <li>API - Create initial platform document, install document is used for all values provided during installation.</li>
      <li>API - Add decommission flag to old platform document and create decommission task</li>
      <li>API - Create deploy cluster task (requests cluster agent to deploy the platform agent in the desired namespace (Step 5)</li>
      <li>API - Create clone platform task (FQDN and settings of previous platform is preserved. i.e abc-bank is now abc-bank-20202506-1)</li>
      <li>Cluster Agent creates platform agent</li>
      <li>Platform agent Cloudflare DNS record is pointed at maintenance page (If name is not cluster bound)</li>
      <li>Platform agent recovers secrets from the backup and copies the old backup to new backup location. (in Azure storage blob “abc-bank” is now “abc-bank-20202506-1”)</li>
      <li>Platform agent installs a new platform with provided name but with same FQDN and X500 </li>
      <li>Acquires platform restore lock (with backup disabled)</li>
      <li>Restore platform to last backup</li>
      <li>Runs upgrade to re-enable backup</li>
      <li>Platform agent Cloudflare DNS record is pointed back to the new platform ingress address</li>
      <li>Remove restore lock</li>
      <li>Platform now active</li>
    </ul>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/mermaid/8.5.2/mermaid.min.js"></script>
  <script>
    mermaid.initialize({
      sequence: { showSequenceNumbers: true },
    });
  </script>
</body>
</html>