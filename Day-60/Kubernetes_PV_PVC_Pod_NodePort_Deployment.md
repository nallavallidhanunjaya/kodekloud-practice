# Kubernetes Persistent Volume, Pod, and NodePort Service Deployment

## Objective

Deploy an Apache web server using a PersistentVolume (PV),
PersistentVolumeClaim (PVC), Pod, and a NodePort Service.

## Requirements

-   **PersistentVolume**
    -   Name: `pv-devops`
    -   Storage Class: `manual`
    -   Capacity: `4Gi`
    -   Access Mode: `ReadWriteOnce`
    -   Volume Type: `hostPath`
    -   Path: `/mnt/itadmin`
-   **PersistentVolumeClaim**
    -   Name: `pvc-devops`
    -   Storage Class: `manual`
    -   Requested Storage: `3Gi`
    -   Access Mode: `ReadWriteOnce`
-   **Pod**
    -   Name: `pod-devops`
    -   Container Name: `container-devops`
    -   Image: `httpd:latest`
    -   Mount Path: `/usr/local/apache2/htdocs`
    -   PVC: `pvc-devops`
-   **Service**
    -   Name: `web-devops`
    -   Type: `NodePort`
    -   NodePort: `30008`

## Kubernetes Manifest

``` yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: pv-devops
spec:
  storageClassName: manual
  capacity:
    storage: 4Gi
  accessModes:
    - ReadWriteOnce
  hostPath:
    path: /mnt/itadmin
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: pvc-devops
spec:
  storageClassName: manual
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 3Gi
---
apiVersion: v1
kind: Pod
metadata:
  name: pod-devops
  labels:
    app: web-devops
spec:
  containers:
    - name: container-devops
      image: httpd:latest
      ports:
        - containerPort: 80
      volumeMounts:
        - name: web-storage
          mountPath: /usr/local/apache2/htdocs
  volumes:
    - name: web-storage
      persistentVolumeClaim:
        claimName: pvc-devops
---
apiVersion: v1
kind: Service
metadata:
  name: web-devops
spec:
  type: NodePort
  selector:
    app: web-devops
  ports:
    - port: 80
      targetPort: 80
      nodePort: 30008
```

## Deployment

``` bash
kubectl apply -f k8s.yaml
```

## Verification

``` bash
kubectl get pv
kubectl get pvc
kubectl get pod
kubectl get svc
kubectl get endpoints web-devops
```

Expected:

-   PV: **Bound**
-   PVC: **Bound**
-   Pod: **Running**
-   Service: **NodePort (30008)**
-   Endpoints should display the Pod IP and port `80`.

## Troubleshooting

### 502 Bad Gateway

If a **502 Bad Gateway** error occurs:

1.  Verify the Pod is running:

    ``` bash
    kubectl get pods
    kubectl describe pod pod-devops
    ```

2.  Check the PV and PVC status:

    ``` bash
    kubectl get pv,pvc
    ```

3.  Verify the Service:

    ``` bash
    kubectl get svc web-devops
    kubectl describe svc web-devops
    ```

4.  Check the Service endpoints:

    ``` bash
    kubectl get endpoints web-devops
    ```

    If the output shows `<none>`, ensure the Pod labels match the
    Service selector.

5.  Verify Apache is running:

    ``` bash
    kubectl logs pod-devops
    kubectl exec -it pod-devops -- curl localhost
    ```

6.  If the mounted directory is empty, create an index page:

    ``` bash
    kubectl exec -it pod-devops -- sh -c 'echo "DevOps Test" > /usr/local/apache2/htdocs/index.html'
    ```

## Notes

-   Mounting the PVC at `/usr/local/apache2/htdocs` replaces the default
    Apache document root.
-   Ensure the Service selector matches the Pod labels exactly.
-   Use `httpd:latest` as required by the task.
