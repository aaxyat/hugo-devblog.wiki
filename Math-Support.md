# Math Support

DevBlog includes built-in support for mathematical expressions using KaTeX. You can write both inline and display math expressions in your Markdown content.

## Configuration

Math rendering is enabled by default. To disable it:

```toml
[params.math]
  disable = true
```

## Using Math Expressions

DevBlog supports the following delimiters for math expressions:

1. Inline math with single dollar signs: `$E = mc^2$
2. Inline math with `\( ... \)`: `\(E = mc^2\)`
3. Display math with double dollar signs:
   ```
   $$
   \frac{d}{dx}e^x = e^x
   $$
   ```
 4. Display math with `\[ ... \]`:
   ```
   \[
   \frac{d}{dx}e^x = e^x
   \]
   ```

## Examples

Inline equation: $E = mc^2$ will appear inline with your text.

Display equation:

$$
\frac{d}{dx}\left( \int_{0}^{x} f(u)\,du\right)=f(x)
$$

**Note**: Sometimes complex math expressions might require additional escaping when used in Markdown.
