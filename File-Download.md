# Save the text to file

- create a Blob
- create objectURL

```jsx
<script>
  let blob = new Blob (["Hello World"], {type: 'text/plain'});
  let url = URL.createObjectURL(blob);
</script>


<h1>Blob 1</h1>
<button>
  <a href={url} download="hello.txt" id="link">Download 1</a>
</button>
```