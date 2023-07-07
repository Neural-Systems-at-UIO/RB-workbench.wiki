if creating a new project add storage of type 
`managed-nfs-storage` and access modes `RWX` we use capacity 50 GiB but up to you.
The mount path must be set to  `/app/persistent_storage` finally you need to initialise an empty projects file with 

```bash 
echo "[]" > file.json
```

while in the persistent_storage directory