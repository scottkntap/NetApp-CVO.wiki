1. Edit the /opt/netapp/databroker/config/local.json file on the broker.
2. JSON text must be in the format below:
{
    "workers":{
        "transferrer":{
            "delete-on-source":true
        }
    }
}

3. Restart the CS service from the cli to force CS to read the configuration options:
> `pm2 restart all`

4. Create the sync relationship and enable the option _Delete files on source_.

https://docs.netapp.com/us-en/occm/task_sync_creating_relationships.html#create-other-types-of-sync-relationships