## File Input



## Sveltestrap Input Examples

```jsx
 <FormGroup>
  <Label for="exampleFile">File</Label>
  <Input type="file" name="file" id="exampleFile" />
  <FormText color="muted">
    This is some placeholder block-level help text for the above input. It's a
    bit lighter and easily wraps to a new line.
  </FormText>
</FormGroup>


<FormGroup>
  <Label for="exampleCustomFileBrowser">File Browser</Label>
  <CustomInput type="file" id="exampleCustomFileBrowser" name="customFile" />
</FormGroup>
<FormGroup>
  <Label for="exampleCustomFileBrowser">File Browser with Custom Label</Label>
  <CustomInput
    type="file"
    id="exampleCustomFileBrowser"
    name="customFile"
    label="Yo, pick a file!" />
</FormGroup>

```

