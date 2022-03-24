### Pastes
<details>
<summary><strong>GET</strong> <code>/api/p/:id</code></summary>
<strong>Get a paste by ID</strong>
<br>
</details>

<details>
<summary><strong>GET</strong> <code>/api/p/r/:id</code></summary>
<strong>Get the raw content of a paste by ID</strong>
<br>
</details>

<details>
<summary><strong>POST</strong> <code>/api/p/n</code></summary>
<strong>Post a new paste</strong>
<br>
cURL:
<br><br>
<pre>
curl 'https://zer0b.in/api/p/n' \
  -H 'Content-Type: application/json' \
  -H 'Accept-Language: en-US,en;q=0.9' \
  --data-raw '{"content":"zzzz"}' 
</pre>
</details>


### Stats
<details>
<summary><strong>GET</strong> <code>/api/s</code></summary>
<strong>Get stats about the instance</strong>
<br>
</details>

<details>
<summary><strong>GET</strong> <code>/api/b/v</code></summary>
<strong>Get the instances version badge</strong>
<br>
</details>

<details>
<summary><strong>GET</strong> <code>/api/b/t</code></summary>
<strong>Get the instances total pastes</strong>
<br>
</details>