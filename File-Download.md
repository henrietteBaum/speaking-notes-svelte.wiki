# Save the text to file

- create a Blob
- create objectURL

## Example 1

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

## Example 2

```jsx
<!-- funktioniert -->

<script>
let noteText = "irgendwas"

   let handleBtnSave = () => {
    const element = document.createElement('a');
    const file = new Blob([noteText], {
      type: 'text/plain; charset=utf-8'
    })
    element.href = URL.createObjectURL(file);
    element.download = 'untitled.md'
    // element.download = filenameSave ? `${filenameSave}` : 'untitled.md';
    document.body.appendChild(element);
    element.click();
  }
</script>

<button on:click={handleBtnSave}>Save</button>
```

## Example 3

[blog.logrocket](https://blog.logrocket.com/programmatic-file-downloads-in-the-browser-9a5186298d5c/)

```jsx
<!-- funktioniert, aber nicht mit parametern -->

<script>
  let filename = "mynote.md";
  let noteText = "some text insides";
  
  function downloadBlob() {
    const file = new Blob([noteText], {
      type: 'text/plain; charset=utf-8'
    })
    // Create an object URL for the blob object
    const url = URL.createObjectURL(file);
    
    // Create a new anchor element
    const a = document.createElement('a');
    
    // Set the href and download attributes for the anchor element
    // You can optionally set other attributes like `title`, etc
  // Especially, if the anchor element will be attached to the DOM
  a.href = url;
  a.download = filename || 'untitled';
  
  // Click handler that releases the object URL after the element has been clicked
  // This is required for one-off downloads of the blob content
  const clickHandler = () => {
    setTimeout(() => {
      URL.revokeObjectURL(url);
      this.removeEventListener('click', clickHandler);
    }, 150);
  };
  
  // Add the click event listener on the anchor element
  // Comment out this line if you don't want a one-off download of the blob content
  a.addEventListener('click', clickHandler, false);
  
  // Programmatically trigger a click on the anchor element
  // Useful if you want the download to happen automatically
  // Without attaching the anchor element to the DOM
  // Comment out this line if you don't want an automatic download of the blob content
  a.click();
  
  // Return the anchor element
  // Useful if you want a reference to the element
  // in order to attach it to the DOM or use it in some other way
  return a;
}
</script>

<button on:click={downloadBlob}>Save</button>

```
