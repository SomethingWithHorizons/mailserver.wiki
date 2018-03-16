'nginx' serves HTTP(S) requests and '[certbot][1]' deploys (requests and maintains) the Let's Encrypt certificates to secure communicative connections over the internet, automated via [cron][2].

## Procedure
```shell
apt install -y nginx certbot cron
```

<!-- REFERENCES -->
[1]:https://certbot.eff.org/
[2]:https://en.wikipedia.org/wiki/Cron