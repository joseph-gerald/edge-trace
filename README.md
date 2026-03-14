![](https://github.com/user-attachments/assets/4e233e60-eddc-40fd-9ff3-621762b1ef5c)

<p align="center">
  Latency based trilateration/geolocation of hosts via Cloudflare's Global Network.
</p>

<br>

## How will it work?
The more locations we have the better the result, so where does one go on to get servers around the world? Edge networks luckily solved that problem for us, giving us global presence.

<br>

<p align="center">
  <img src="https://github.com/user-attachments/assets/a0dc4de5-de0c-451d-b53a-6f56c9c54772">
</p>
<p align="center">
  Taken from <a href="https://blog.foxio.io/ja4+-network-fingerprinting">JA4+ Blog Post</a>
</p>


<br>

## How well does this work?
Hopefully usable data but there is so much noise that this will probably only be able to tell the continent (if we're lucky) 💔

<br>

## But why?
I need to find the location of a host behind Cloudflare to optimize for latency and wanted to use a few days automating it instead of using a few minutes asking or testing for latencies manually.

<br>
<br>
<br>

Inspired by [FoxIO's work](https://blog.foxio.io/ja4+-network-fingerprinting)
![](https://github.com/user-attachments/assets/8f045982-de02-4292-a310-992b08075e6a)
