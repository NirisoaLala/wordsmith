# [English](README.en.md)

# [French](README.fr.md)

kubectl create namespace wordsmith --dry-run=client -o yaml > namespace.yaml

kubectl create deployment web -n wordsmith --image=nirisoalala/wordsmith:web --dry-run=client -o yaml > web-deployment.yaml

kubectl expose deployment web -n wordsmith --port=80 --dry-run=client -o yaml > web-service.yaml

kubectl apply -f namespace.yaml
kubectl apply -f web-deployment.yaml
kubectl apply -f web-service.yaml

kubectl create deployment words -n wordsmith --image=nirisoalala/wordsmith:words --dry-run=client -o yaml > words-deployment.yaml

kubectl expose deployment words -n wordsmith --port=8080 --dry-run=client -o yaml > words-service.yaml

kubectl apply -f words-deployment.yaml
kubectl apply -f words-service.yaml

kubectl create deployment db -n wordsmith --image=nirisoalala/wordsmith:db --dry-run=client -o yaml > db-deployment.yaml

kubectl expose deployment db -n wordsmith --port=5432 --dry-run=client -o yaml > db-service.yaml

kubectl apply -f db-deployment.yaml
kubectl apply -f db-service.yaml

kubectl port-forward svc/web -n wordsmith 9999:80
