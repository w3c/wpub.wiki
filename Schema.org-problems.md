
- Values of properties like "author", "editor", etc, should be order sensitive (much like the recipe discussion at schema.org). There should be a `"@container":"@list"` in the overall schema.org context file. Alternatively, is it acceptable to add these statements to a publication specific context file?
- What is the mechanism to extend the list of `CreativeWorks`
- There should be a way to set the overall language of the JSON-LD data, ie, for all textual information in the manifest. What this means is that the following JSON-LD idiom should be processed
```
"@context": [
	"http://schema.org",
	{
		"@language" : "fr"
	}
]
```
- There should be a way to set the language for an individual textual information. What this means is that the following JSON-LD should be processed:
```
"name": {
	"@value" : "Marcel Proust",
	"@language" : "fr"
}
```
- As a bonus, it would be great if the language indexing mechanism was also acceptable...
- The domain of `fileFormat` (or `encodingFormat`) should also include `LinkRole` (see also https://github.com/schemaorg/schemaorg/issues/1959)
- See https://idpf.github.io/epub-vocabs/package/a11y/