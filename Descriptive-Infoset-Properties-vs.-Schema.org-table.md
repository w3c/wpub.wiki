I have made a first pass at trying to map the [list of descriptive properties](https://github.com/w3c/wpub/issues/197#issue-323239952) as listed by @bigbluehat, onto schema.org. As JSON is our base serialization syntax, it makes sense to consider JSON-LD and schema.org as a first approximation for the serialization...

| **WPM term** | **Schema.org term** | **Notes** |
| -------- | --------------- | ----- |
| [Accessibility](https://w3c.github.io/wpub/#wp-a11y) | [accessibilityAPI](http://schema.org/accessibilityAPI) & co. | The family of terms have already been defined, just use it... |
| [Address](https://w3c.github.io/wpub/#wp-address) | [url](http://schema.org/url)
| [Canonical Identifier](https://w3c.github.io/wpub/#wp-canonical-identifier) | \@url (from JSON-LD), or [identifier](http://schema.org/identifier) | It must be checked whether the values of identifiers work for WP in general, and whether we need to propose additional ones. Note that there is a separate [isbn](http://schema.org/isbn) property, but no separate, e.g., doi. |
| [Cover](https://w3c.github.io/wpub/#wp-cover) |  | _**Haven't found anything for cover**_. [image](https://schema.org/image) is the closest, but its use is more vague. |
| [Creators](https://w3c.github.io/wpub/#wp-creators) | [author](https://schema.org/author), [creator](https://schema.org/creator), [translator](https://schema.org/translator), [illustrator](https://schema.org/illustrator), [editor](https://schema.org/editor)… | schema.org has several categories that the WP doc, currently, does not differentiate. All these map to [Person](https://schema.org/Person) instances. To be checked: it is possible to use the `[…]` JSON(-LD) idiom to designate several authors but, by default, those are not in strict order. There is a discussion at schema.org on how to specify that order is important (which a WPM would need) |
| [Language and base direction](https://w3c.github.io/wpub/#wp-language-and-dir) | [inLanguage](http://schema.org/inLanguage) | The value is either a text (using BCP 47) or a [Language](http://schema.org/Language) instance. _**There is no term on base direction, though**_. |
| [Last Modification Date](https://w3c.github.io/wpub/#wp-mod-date) | [dateModified](http://schema.org/dateModified) | Value is (possibly) a [Date](http://schema.org/Date) instance, using ISO 8601 date format. |
| [Publication Date](https://w3c.github.io/wpub/#wp-pub-date) | [datePublished](http://schema.org/datePublished) | Value is (possibly) a [Date](http://schema.org/Date) instance, using ISO 8601 date format. |
| [Privacy Policy](https://w3c.github.io/wpub/#wp-privacy) | | _**Haven't found anything for privacy policy**_. |
| [Reading Progression direction](https://w3c.github.io/wpub/#wp-reading-progression) | | _**Haven't found anything for reading progression**_. |
| [Title](https://w3c.github.io/wpub/#wp-title) | [name](http://schema.org/name) | It is a little bit strange to use this term, but is it inherited from the general [Thing](http://schema.org/Thing) instance, so it does make sense. However, the value is just Text; it may be necessary to have language mapped list of texts in the general case, not sure whether it fits the schame.org structure. |

Note that there are also a number of features in schema.org that is not part of the official WP infoset, but may become useful in practice:

- categorization of publications: [Article](http://schema.org/Article), [Book](http://schema.org/Book), [PublicationIssue](http://schema.org/PublicationIssue),…, although the categorization is clearly not exhaustive (and may be a bit ad-hoc)
- there is an _extension_ called `bib.schema.org` that contains a number of other categories and terms: [Chapter](https://bib.schema.org/Chapter), [ComicStory](https://bib.schema.org/ComicStory) with its own specific types of creators, [Thesis](https://bib.schema.org/Thesis), [Audiobook](https://bib.schema.org/Audiobook),…
- a number of terms are defined in schema.org that, though not mentioned in the infoset, may become useful in practice: [copyrightHolder](http://schema.org/copyrightHolder), [genre](http://schema.org/genre), [keywords](http://schema.org/keywords),… (see in, e.g., [Book](http://schema.org/Book))

There is also a mechanism to define an [“extension”](http://schema.org/docs/extension.html) to schema.org, if we feel there is a need for further terms.

See also [Ben’s encoding of Moby Dick](https://github.com/w3c/wpub/blob/master/experiments/html-schema-org-json-ld/index.html) that uses essentially the same terms…
