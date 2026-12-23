# Shamil's Notepad

This blog serves as a personal notepad, capturing solutions discovered, useful tools, and lessons learned along the way: https://shamilnabi.github.io

## Hugo Setup

Install `curl`:

```powershell
sudo apt-get install curl
```

Download the latest `hugo` Debian package from [GitHub Releases](https://github.com/gohugoio/hugo/releases):

```powershell
curl --output hugo.deb -LJ  https://github.com/gohugoio/hugo/releases/download/v0.173.0/hugo_0.173.0_linux-amd64.deb
```

Install `hugo` and remove the downloaded `.deb` file:

```powershell
sudo dpkg -i hugo.deb && rm hugo.deb
```

Verify the `hugo` version:

```powershell
hugo version
```

Create a new post:

```powershell
hugo new content/posts/new-article.md
```

Start the `hugo` server:

```powershell
hugo server
```