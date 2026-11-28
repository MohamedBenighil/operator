# Commands 
```
kubebuilder init --domain my.domain --repo my.domain/guestbook
```


# Create an API
```
kubebuilder create api --group webapp --version v1 --kind Guestbook

# create resource : y
api/v1/guestbook_types.go # define the API 


# create controller: y 
internal/controller/guestbook_controller.go # implement the reconciliation
```

# make manifests
```
make manifests
```

# Test it out
```
# Install the CRDs 
make install

# run your controller ( forground )
make run
```

# Install instances of custom resources
```
# add in ./config/samples/webapp_v1_guestbook.yaml:
spec:
  foo: bar

kubectl apply -k config/samples/

kubectl get guestbooks.webapp.my.domain guestbook-sample -o yaml

```