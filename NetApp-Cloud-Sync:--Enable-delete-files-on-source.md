1. Connect to the broker VM via SSH.
2. Edit the `/opt/netapp/databroker/config/local.json` file on the broker.
3. JSON text must be in the format below:

![](https://github.com/scottkntap/NetApp-CVO/blob/main/cloud-sync-local-json.png?raw=true)

4. Restart the CS service from the cli to force CS to read the configuration options:
> `pm2 restart all`

5. Create the sync relationship and enable the option _Delete files on source_.

https://docs.netapp.com/us-en/occm/task_sync_creating_relationships.html#create-other-types-of-sync-relationships