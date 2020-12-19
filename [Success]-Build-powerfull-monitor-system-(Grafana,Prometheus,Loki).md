# Background
App Mesh can manage all app applications running on Linux and provide build-in Prometheus exporter the metrics can be used to monitor hosted application detail running behavior. Loki can be used to collect all applications and App Mesh logs.

Grafana can be used as Prometheus and Loki web portal, with those components, we can build a runtime metrics and log aggregate system with a flexible GUI.

# Deploy all component by docker compose

## install docker-compose
```
sudo curl -L "https://github.com/docker/compose/releases/download/1.27.4/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose
```

## Clone App Mesh source files
```
git clone --depth=1 https://github.com/laoshanxi/app-mesh.git
cd app-mesh
```

## Deploy App Mesh with GUI
```
cd app-mesh/script
$ docker-compose -f docker-compose-appmesh.yaml up -d
Creating apppmesh_appmesh_1    ... done
Creating apppmesh_consul_1     ... done
Creating apppmesh_appmesh-ui_1 ... done
```

## Deploy Grafana, Prometheus, Node Exporter, promtail
```
cd app-mesh/script
docker-compose -f docker-compose.yaml up -d
```