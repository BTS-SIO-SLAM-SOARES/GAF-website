# Game Asset Factory

This repository preserves the studio website I worked on during my web development internship at Game Asset Factory. The [live website](https://gameassetfactory.com/home/) can change independently of this archive. The [recorded demo](docs/demo.mp4) shows the version presented during the project.

## Preview locally

From the repository root, start the PHP development server on the loopback interface.

```sh
php -S 127.0.0.1:8000
```

Open [the home page](http://127.0.0.1:8000/api/index.php?page=home), then [the gallery](http://127.0.0.1:8000/api/index.php?page=gallery). The navigation should remain in place while the page content changes. Stop the server with Ctrl+C.

## Routing and assets

[api/index.php](api/index.php) selects a PHP template from the `page` query parameter. Other page names include `products`, `jobs`, `contact` and `mention`. Styles, scripts and images are served from `css/`, `js/` and `img/`.

The deployed site uses [Vercel rewrites](vercel.json) to translate paths such as `/gallery/` into PHP requests. The PHP development server does not apply those rules. Use the query URLs above to preview individual pages. External services and form delivery are outside this local check.

## Community

[Game Asset Factory on Discord](https://discord.gg/BcKRShP)

## License

This project is open-source under the MIT License. See the [LICENSE](LICENSE) file for details.

**Important:** The design, layout, visual representation, and original images are the exclusive property of GameAssetFactory and are **NOT** covered by the MIT license. Some portions of the underlying codebase are open-source and remain the property of their respective authors.