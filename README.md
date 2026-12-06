<div align="center">

# 🎓 Thrirex — Class Website Collection

**A shared home for a class website and individual student web projects.**

![HTML 5](https://img.shields.io/badge/HTML-5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-663399?style=flat&logo=css&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-C99500?style=flat&logo=javascript&logoColor=white)

</div>

---

Thrirex contains a static class homepage, a student-site directory, and individual projects under `Website_Murid_X3/`. The collection includes personal pages, articles, and coursework built with HTML, CSS, and JavaScript.

## Browse the project

| Path | Purpose |
| --- | --- |
| [index.html](index.html) | Class homepage |
| [webmurid.html](webmurid.html) | Directory of student websites |
| [Website_Murid_X3/](Website_Murid_X3/) | Individual student projects |
| `css/`, `js/`, `style/`, `images/` | Shared homepage assets |

## Run locally

Clone the repository, then serve it with Python 3:

```bash
git clone https://github.com/joshuasetiawann/thrirex.git
cd thrirex
python -m http.server 8000 --bind 127.0.0.1
```

Open **http://127.0.0.1:8000** and follow the student-directory links. The root website does not require a Node build step. Some individual student folders contain their own package manifests and tooling; follow those projects' instructions separately.

## Working with the collection

- Keep student folder names and relative links intact when editing the directory.
- Check filename capitalization before publishing to a case-sensitive host.
- Some pages load fonts, scripts, or media from external services and need internet access.
- Preserve each student's authorship and the attribution included with templates and assets.

This is an educational collection with different layouts and dependency versions, not a single application with one shared backend or test suite. No ownership of every included student project or third-party asset is implied.
