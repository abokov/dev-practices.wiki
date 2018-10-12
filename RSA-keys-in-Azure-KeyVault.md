Best ever way to keep your RSA keys in Azure KeyVault is using this short bash lines:

### Save key in
```
az keyvault secret set --vault-name myvaultname --name mysecretname --file ./myprivatekey
```

### Restore key from Azure KeyVault
```
az keyvault secret download --vault-name myvaultname --name mysecretname --encoding ascii --query "value" --file ./myrestored_privatekey 
```
### Restore public key from that file
```
ssh-keygen -y -f .\myrestored_privatekey > .\myrestored_publickey
```
