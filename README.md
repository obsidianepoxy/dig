# dig

A DNS lookup terminal that runs in your browser. Green on black, `/commands`, a MOTD — and a real resolver behind it.

**Live:** https://obsidianepoxy.github.io/dig/

## What it does

Type a domain, get the records. A, AAAA, MX, TXT, NS, CNAME, SOA, PTR, CAA, SRV, HTTPS — plus reverse lookups with `-x`.

```
example.com          # A record
example.com MX       # mail
example.com TXT      # everything else
-x 1.1.1.1           # reverse
help                 # the command list
```

## How it works

One HTML file, no build step, no dependencies. Queries go from your browser straight to Cloudflare's DNS-over-HTTPS JSON endpoint — there is no server of mine in between, and no key to leak.

Arrow keys walk your history. `clear` wipes the screen.

## Run it

Open `index.html`, or `python3 -m http.server` and visit localhost.

## License

MIT
