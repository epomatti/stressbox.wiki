| Endpoint | Arguments | Functionality | Example |
|----------|-----------|-------------|---------|
| /        | -       | Returns a static "OK" | curl localhost:8080 |
| /cpu     | x={number} | Fibonacci sequence | curl localhost:8080/cpu?x=42 |
| /envs    | env={var} | Environment variable | curl localhost:8080/envs?env=DB_NAME |
| /json    | count={n} | Returns a JSON batch | curl localhost:8080/json?count=10 |
| /tcp     | tcp={addr} | TCP connection | curl localhost:8080/tcp?address=google.com:443 |

## Simple check



## `/cpu`

Runs a Fibonacci sequence to force high CPU demand. Use with your favorite load testing tool to test your auto-scaling configuration and other resilience scenarios.

- Path: `/cpu=x={n}`

Example:

```sh
curl localhost:8080/cpu?x=40
```

## Environment Variables

## JSON

## TCP