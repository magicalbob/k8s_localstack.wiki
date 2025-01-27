# aws cli messing

## logs

### getting log events

```
	aws logs get-log-events \
	    --log-group-name /ec2/var/log \
	    --log-stream-name test-stream
```

### putting log events

```
	aws logs put-log-events \
	    --log-group-name /ec2/var/log \
	    --log-stream-name test-stream \
	    --log-events "[{\"timestamp\":$(($(date +%s) * 1000)),\"message\":\"Test_log_message1\"}]"
```
