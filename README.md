# Deployment — Servicios en Kubernetes

Manifiestos de despliegue de la plataforma de servicios sobre Kubernetes: red, balanceo, ingesta de datos y bases de datos, todo con YAML plano y `kubectl apply`.

## Qué se despliega

### Red y acceso

- **Calico** — CNI del clúster (`calico-oficial.yaml`)
- **MetalLB** v0.13.9 — LoadBalancer en modo L2 (`metalLB-manifiestoV0.13.9.yaml`, `metalLB-ipPoll.yaml`)
- **NGINX Ingress Controller** v1.12.1 — (`ingress-nginx-controller-V1.12.1-manifiesto.yaml`)

### Datos e IA

- **Apache NiFi** — ingesta y procesamiento de datos (`nifi-standalone.yml`)
- **Neo4j** — base de datos de grafos (`neo4-standalone.yaml`)
- **Qdrant** — base de datos vectorial (`qdrant.yaml`)
- **MongoDB** — (`mongo-soberania-k8s.yaml`)
- **Redis HA** — (`redis-k8s-HA.yaml`)
- **Oracle** — (`oracle-soberania-k8s.yaml`)

## Uso

```bash
# Validar antes de aplicar
kubectl apply --dry-run=client -f <archivo>.yaml

# Aplicar un componente
kubectl apply -f metalLB-manifiestoV0.13.9.yaml
kubectl apply -f ingress-nginx-controller-V1.12.1-manifiesto.yaml
```

Aplica primero la capa de red (Calico, MetalLB, ingress) y después los servicios de datos, en el orden que necesite tu entorno.

## Relación con los demás repositorios

- `kubernetes` — instalación offline del clúster donde corre todo esto.
- `manifiestos` — colección completa de manifiestos de servicios, con su documentación.
- `OracleDataGuard` — Oracle 23c en alta disponibilidad con DataGuard sobre este mismo clúster.

## Notas

- Los manifiestos contienen valores de desarrollo/prueba en los secrets: cámbialos antes de usarlos en producción.
- Las IPs de los pools de MetalLB y los nodos están fijadas a esta infraestructura: revisa `metalLB-ipPoll.yaml` y los `nodeSelector` antes de reutilizarlos en otro clúster.

## Autor

Jovanni Segura Isla — Senior DevOps Engineer | Senior Oracle DBA, 25+ años de experiencia. Migración de DC/OS a Kubernetes, despliegues 85% más rápidos y alta disponibilidad Oracle del 99.9%.
