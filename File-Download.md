# Save the text to file
- save text-content to a variable
- use this variable to create a Blob-Object
- create objectURL with the new Blob-Object

## Example 1

Just to explain, how to use Blob and objectURL, this example does not work with `writables`, because the Blob is created once at the beginning, when the store is still empty (see explanation and link below):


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
let noteText = "some nice words"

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

## Example 4 - used for this app:

[Stackoverflow - H.B.](https://stackoverflow.com/questions/72502798/svelte-how-to-create-a-blob-from-writable-store/72503071#72503071)
￼
￼
>The main issue is, that the code is not reacting to the changes. The Blob is created once at the beginning, when the store is still empty. You could make it reactive using $:, but that is not a great idea, as it unnecessarily re-creates the Blob over and over.

>I would recommend using a click handler on the button (the link inside it is invalid HTML anyway), and then creating the Blob there:

___


```jsx
<script>
  
  import { textStore } from "./TextStore.js";

  function onDownload(filename) {
    const blob = new Blob([$textStore], {type: 'text/plain'});
    const url = URL.createObjectURL(blob);
    const link = document.createElement('a');
    link.download = filename || 'untitled.md';
    link.href = url;
    link.click();
    URL.revokeObjectURL(url); // Object URLs should be revoked after use
}
</script>

<textarea bind:value={$textStore} />
<br>

<button on:click={onDownload($filename)}>Save</button>
```

### link
In JavaScript, a link can be created dynamically, simulating a click by link.click(). 
After this action, the download will start automatically.


### revokeObjectURL
If you pass a Blob (or a File) that has been generatet, then the Blob has to be stored in memory, and the blobURI will indeed keep being a pointer to this Blob and its data, until the document or the page has been closed. 
So it should be revoked, when you don't need it anymore.

>W3docs:

>Particularly, when there exists a mapping for a Blob, it can reside in the memory. The browser is not able to get rid of it.
>On document onload, the mapping is automatically cleared, so, then, objects will be freed. But, in case of a long-living app, it won’t happen soon. So, in case of creating a URL, the Blob can hang in memory.
>With URL.revokeObjectURL(url), you can remove the reference from the internal mapping, letting the Blob to be deleted, freeing the memory.
___


## Filedownload without Blob:

https://stackoverflow.com/questions/3665115/how-to-create-a-file-in-memory-for-user-to-download-but-not-through-server

```jsx
<script>
  import { textStore } from "./TextStore.js";

  function downloadFile() {
    let element = document.createElement("a");
    element.setAttribute(
      "href",
      "data:text/text;charset=utf-8," + encodeURI($textStore)
      );
      element.setAttribute("download", "untitled.txt");
      element.click();
    }
</script>

<textarea bind:value={$textStore} cols="30" rows="5"></textarea>

<button on:click={downloadFile}>Save</button>
```

___

Further reading:
https://www.w3docs.com/learn-javascript/javascript-blob.html