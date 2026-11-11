# Teemii

Chart de Helm de Teemii (lector y gestor de mangas).

## Parámetros

| Clave                               | Descripción                                                          | Default                    |
| ----------------------------------- | -------------------------------------------------------------------- | -------------------------- |
| `backend.image.repository`          | Imagen del backend                                                   | `dokkaner/teemii-backend`  |
| `backend.image.tag`                 | Tag de la imagen del backend                                         | `latest`                   |
| `backend.image.pullPolicy`          | Política de descarga de la imagen                                    | `IfNotPresent`             |
| `backend.replicas`                  | Réplicas del backend                                                 | `1`                        |
| `backend.url`                       | Host al que nginx reenvía `/api` y `/socket.io`; vacío usa el Service del release | `""`          |
| `backend.service.type`              | Tipo de Service del backend                                          | `ClusterIP`                |
| `backend.service.apiPort`           | Puerto de la API                                                     | `3000`                     |
| `backend.service.socketPort`        | Puerto de socket.io                                                  | `1555`                     |
| `backend.env`                       | Variables de entorno extra del backend                               | `{}`                       |
| `backend.persistence.enabled`       | Crea un PVC para `/data`                                             | `true`                     |
| `backend.persistence.storageClass`  | StorageClass del PVC; vacío usa la del clúster                       | `""`                       |
| `backend.persistence.size`          | Tamaño del volumen                                                   | `1Gi`                      |
| `backend.persistence.mountPath`     | Ruta de montaje del volumen                                          | `/data`                    |
| `backend.resources`                 | Requests y limits del backend                                        | `{}`                       |
| `frontend.image.repository`         | Imagen del frontend                                                  | `dokkaner/teemii-frontend` |
| `frontend.image.tag`                | Tag de la imagen del frontend                                        | `latest`                   |
| `frontend.image.pullPolicy`         | Política de descarga de la imagen                                    | `IfNotPresent`             |
| `frontend.replicas`                 | Réplicas del frontend                                                | `1`                        |
| `frontend.service.type`             | Tipo de Service del frontend                                         | `NodePort`                 |
| `frontend.service.port`             | Puerto del Service del frontend                                      | `8080`                     |
| `frontend.service.nodePort`         | NodePort fijo (solo con `type: NodePort`); vacío lo asigna Kubernetes | `30080`                   |
| `frontend.env.VITE_APP_TITLE`       | Título de la app                                                     | `Teemii`                   |
| `frontend.env.VITE_APP_PORT`        | Puerto interno de la app                                             | `"80"`                     |
| `frontend.waitForBackend.enabled`   | Init container que espera al backend antes de arrancar nginx         | `true`                     |
| `frontend.waitForBackend.image`     | Imagen del init container                                            | `busybox:1.36`             |
| `frontend.resources`                | Requests y limits del frontend                                       | `{}`                       |
| `ingress.enabled`                   | Crea un Ingress                                                      | `false`                    |
| `ingress.className`                 | IngressClass                                                         | `nginx`                    |
| `ingress.host`                      | Host del Ingress                                                     | `teemii.local`             |
| `ingress.annotations`               | Anotaciones del Ingress                                              | `{}`                       |

## Instalar

```bash
helm repo add teemii https://evervegasuazo-una.github.io/teemii-charts/
helm repo update
helm search repo teemii --versions
helm install teemii-test teemii/teemii
```

Con valores propios:

```bash
helm install teemii-test teemii/teemii \
  --set frontend.image.tag=alpha-1.0.0 \
  --set backend.persistence.size=2Gi
```

O con un archivo: 

```bash
helm install teemii-test teemii/teemii -f <file>
```

Para ver todos los valores por defecto: `helm show values teemii/teemii`.

## Verificar

```bash
helm list
helm status teemii-test
```

Si `frontend.service.type` es `NodePort`, la app queda en el puerto `30080` del nodo. Con port-forward:

```bash
kubectl port-forward svc/teemii-test-frontend 8080:8080
```

Abrir en [http://localhost:8080](http://localhost:8080).

## Limpiar

```bash
helm uninstall teemii-test
helm repo remove teemii
```