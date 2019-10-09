Secret 만드는 방법


echo -n 'inina' > ./user.txt
echo -n 'paswd' > ./pass.txt

kubectl create secret generic user-pass-secret --from-file=./user.txt --from-file=./pass.txt

-> secret/test-secret created

kubectl get secret/test-secret -o yaml

->apiVersion: v1
data:
  pass.txt: cGFzd2Q=
  user.txt: aW5pbmE=
kind: Secret
metadata:
  creationTimestamp: "2019-10-09T09:48:19Z"
  name: test-secret
  namespace: default
  resourceVersion: "229316"
  selfLink: /api/v1/namespaces/default/secrets/test-secret
  uid: ea322537-9aef-4276-9ef5-9e0699ebe1c0
type: Opaque