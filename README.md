## Linkning:

Use 

```markdown

[]()

Simon [GitHub](https://github.com/SimonR-prog) | [LinkedIn](www.linkedin.com/in/simon-r-250a5232a)

```

To show of links in markdown like this:

Simon [GitHub](https://github.com/SimonR-prog) | [LinkedIn](www.linkedin.com/in/simon-r-250a5232a)

## Images:

Drag and drop a image into the readme and than add the url to src in:

```markdown
<img src="" width="400">
```

Preview the image and change between width/height to make the image bigger.

## Showing of code in the readme:

You can display code in Markdown using:

````markdown
```language
YOUR CODE HERE
```
````

List of language identifiers you can use for syntax highlighting in Markdown:

| Category | Language / File Type | Markdown Syntax (` ```language `) | Example File Extension |
|-----------|---------------------|-----------------------------------|------------------------|
| **Backend / Programming** |  |  | |
|  | C# | `csharp` or `cs` | `.cs` |
|  | C++ | `cpp` | `.cpp`, `.h` |
|  | C | `c` | `.c`, `.h` |
|  | Java | `java` | `.java` |
|  | Python | `python` | `.py` |
|  | Ruby | `ruby` | `.rb` |
|  | Go | `go` | `.go` |
|  | Rust | `rust` | `.rs` |
|  | Kotlin | `kotlin` | `.kt` |
|  | Swift | `swift` | `.swift` |
|  | PHP | `php` | `.php` |
|  | Dart | `dart` | `.dart` |
|  | Scala | `scala` | `.scala` |
|  | R | `r` | `.r` |
|  | Perl | `perl` | `.pl` |
|  | Haskell | `haskell` | `.hs` |
| **Web / Frontend**  |  |  | |
|  | HTML | `html` | `.html`, `.htm` |
|  | Razor | `razor` | `.cshtml` |
|  | CSS | `css` | `.css` |
|  | SCSS / SASS | `scss` or `sass` | `.scss`, `.sass` |
|  | JavaScript | `js` | `.js` |
|  | JSX (React) | `jsx` | `.jsx` |
|  | TypeScript | `ts` | `.ts` |
|  | TSX (React + TypeScript) | `tsx` | `.tsx` |
|  | Vue | `vue` | `.vue` |
| **Config / Data Formats**  |  |  | |
|  | JSON | `json` | `.json` |
|  | YAML | `yaml` or `yml` | `.yaml`, `.yml` |
|  | TOML | `toml` | `.toml` |
|  | INI | `ini` | `.ini` |
|  | XML | `xml` | `.xml` |
|  | Properties | `properties` | `.properties` |
| **Shell / Scripts** 
|  | Bash / Shell | `bash` or `sh` | `.sh` |
|  | PowerShell | `powershell` | `.ps1` |
|  | Batch | `bat` or `cmd` | `.bat` |
|  | Dockerfile | `dockerfile` | `Dockerfile` |
|  | Makefile | `makefile` | `Makefile` |
|  | SQL | `sql` | `.sql` |
| **Markup / Text / Docs**  |  |  | |
|  | Markdown | `markdown` or `md` | `.md` |
|  | LaTeX | `latex` | `.tex` |
|  | CSV | `csv` | `.csv` |
|  | Diff / Patch | `diff` | `.diff`, `.patch` |
|  | Plaintext | *(no language or `text`)* | `.txt` |
| **Other / Specialized** |  |  |  |
|  | GraphQL | `graphql` | `.graphql`, `.gql` |
|  | JSON5 | `json5` | `.json5` |
|  | Nginx | `nginx` | `.conf` |
|  | Apache | `apache` | `.conf` |
|  | Regex | `regex` | *(n/a)* |
|  | Assembly | `asm` | `.asm` |
|  | Lisp | `lisp` | `.lisp`, `.cl` |
|  | Elixir | `elixir` | `.ex`, `.exs` |
|  | Solidity | `solidity` | `.sol` |
|  | MATLAB | `matlab` | `.m` |
|  | VBA | `vba` | `.vba` |
|  | Visual Basic | `vb` | `.vb` |

If a language isn’t listed, you can still write:

````markdown
```text
Your code here
```
````

To display it without syntax highlighting.

<h2>Making lists and using html.</h2>

You can use some html in markdown, like below we have a list of tasks. We can use <br> to create line breaks which makes it end up closer together and looks nicer than just putting the list line by line.

<h3>With br:</h3>

````markdown
Exclude the default color themes from even showing. <br>
Add our own color themes. <br>
Add our own logo. <br>
Make it work for light and dark mode. <br>
````
<h3>We get a list like this:</h3>

Exclude the default color themes from even showing. <br>
Add our own color themes. <br>
Add our own logo. <br>
Make it work for light and dark mode. <br>

<h3>Without br:</h3>

````markdown
Exclude the default color themes from even showing.
Add our own color themes.

Add our own logo.

Make it work for light and dark mode.
````

<h3>Without it, it either screws it up and adds it on the same line or you have an unneccesary gap between the lines like this:</h3>

Exclude the default color themes from even showing.
Add our own color themes.

Add our own logo.

Make it work for light and dark mode.













<h1>Sources:</h1>

Markdown guide: https://www.markdownguide.org/basic-syntax/









