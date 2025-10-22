```
for i in {1..60}; do
  [ "$(curl -s -o /dev/null -w "%{http_code}" http://localhost:8080/actuator/health)" = "200" ] && echo "OK" && exit 0
  sleep 1
done
echo "Timeout after 60s" && exit 1
```
