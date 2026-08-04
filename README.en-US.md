

# SMS

SMS sending and receiving platform built with Raspberry Pi and Air780E

```
GET:
  /random_key?range=(uses default if not provided)&length=(defaults to 8)
POST:
  /send_sms?key=(access key, not required if logged in via web)&sender=(sender)&phone=(phone number)&message=(SMS content)
```

Specific configuration details are in config.ini.

## To set this up, please read this blog post first. It contains detailed instructions and a list of required materials.

[https://blog.akvicor.com/posts/project/sms](https://blog.akvicor.com/posts/project/sms/)
