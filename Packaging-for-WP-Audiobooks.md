A packaging standard is required for Audiobooks, and WP as a whole. The best option would be to find something that works for both WP and Audiobooks, unless technical requirements prevent it. To make the best decision, it is best to compare the potential options. 

**TODO:**
* [ ] add info on [Matroska](https://matroska.org/) and it's relationship to [WebM](https://www.webmproject.org/)

|    | OCF | OCF (lite) | Pure ZIP | OPC | MPEG4 Part 14 | Web Packaging | HEIF |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Specification link | [Link](https://w3c.github.io/publ-epub-revision/epub32/spec/epub-ocf.html) | [OCF Lite] | [Link](https://pkware.cachefly.net/webdocs/casestudies/APPNOTE.TXT) | [Link](https://en.wikipedia.org/wiki/Open_Packaging_Conventions) | [Link](https://mpeg.chiariglione.org/standards) | [Link](https://github.com/WICG/webpackage) | [dsinger preso](tk) |
| Spec status | mature, IDPF rec, CG draft | doesn't exist | mature | mature, ISO/IEC | mature | wildly experimental | unknown |
| Format | Zip | Zip | Zip | Zip | MP4 | CBOR | n/a? |
| Where to start? | `/META-INF/container.xml` points to `package.opf` | `index.html`? other well-known filename? | no convention | --- | n/a | WAM manifest with `start_url`? | ? |
| What system(s) supports it? | EPUB Reading Systems | ? | everything but browsers | ? | iTunes, various audio/media players | Chrome behind flags | ? |
| Additional features | digital signatures, encryption, multiple renditions | ? | ? | ? | bookmarkable | provides signed web origin | ? |
| Pros | widely used in EPUB, well understood | can be designed to our requirements? | ubiquitous, simple | ? | you can make and listen to audio books today | compatible with web security model | ? |
| Cons | more complex than needed | doesn't yet exist | boring | ? | hard to figure out capabilities; [possibly patent encumbered](https://en.wikipedia.org/wiki/Comparison_of_video_container_formats) | not ready, lots of complexity | ? |

## Requirements and Success Criteria
Packaging for WP and Audiobooks should fit into the following requirements:
* Simple - the option we choose should be straightforward and understandable to the industry
* Distributable
* Streamable

## Key Questions for Consideration
* What should be encoded vs. contained? 
