### Options
Add the shortcode `[wp_live_search]` to a page or something. There's a few shortcode attributes that you can use, and are as follows:

`type=""`  
Your choices are `posts` or `pages`. Defaults to `posts`. You can also pass `type,type` to search multiple post types. For example `type="recipes,books"`

`multi=""`  
By default this is turned off. Set this to true only if you're using multiple post types above.

`placeholder=""`  
The text displayed in the input. Defaults to `Search...`.

`results=""`  
The text displayed for the results. Defaults to `entries found`.

`target=""`  
An optional target UL parent to send the search results to. Example `target="#someotherdiv"`.

---

### Disable Stylesheet
Use `define('WPLS_DISABLE_STYLE', true);` and the CSS file will not be loaded.