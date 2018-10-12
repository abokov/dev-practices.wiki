Best ever way to keep your RSA keys in Azure KeyVault is using this short bash lines:

h1. Save key in
```
az keyvault secret set --vault-name myvaultname --name mysecretname --file ./myprivatekey
```

h1. Restore key from Azure KeyVault
```
az keyvault secret download --vault-name myvaultname --name mysecretname --encoding ascii --query "value" --file ./myrestored_privatekey 
```
h1. Restore public key from 
```
ssh-keygen -y -f .\myrestored_privatekey > .\myrestored_publickey
```
