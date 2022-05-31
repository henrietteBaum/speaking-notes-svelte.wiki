## FileReader

The user should be able to open an existing file in order to edit it.

The FileReader API is used here to access the contents of the file. 

The file content is stored in a variable, a `writable store` with the name `textStore` and is then available for editing by the user, the Markdown preview and the speech synthesis.

Basic Example:

```jsx
<script>
  import { textStore } from "../stores/TextStores.js";

  let files;
  let content;

  const handleFileSelected = (e) => {
    let file = e.target.files[0];
    let reader = new FileReader();
    reader.readAsText(file);
    reader.onload = (e) => {
      content = e.target.result;
      $textStore = content;
    };
    console.log({ $textStore });
  };
</script>

<div>
  <input on:change={handleFileSelected} type="file" bind:files />
</div>

{#if files && files[0]}
  <p>
    {files[0].name}
  </p>
{/if}

<p>{content}</p>

```

