# aws cli messing

## logs

### getting log events

```
	aws logs get-log-events \
	    --log-group-name /ec2/var/log \
	    --log-stream-name test-stream
```
