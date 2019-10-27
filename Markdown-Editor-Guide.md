1. import editor on js: `import Editor from '@/components/editor/Editor'`
2. insert Editor component into vue file

```
<div>
  <input type="hidden"
         v-model="text"
         name="text"
         v-validate.disable="'required'" />
  <Editor label="text"
          v-model="text"
          placeholder="Insert text here">
  </Editor>
  <div v-if="errors.has('text')"><span class="input-invalid-message">{{ errors.first('text') }}</span></div>
</div>
```

