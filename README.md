# Karibu TUM Website

Karibu TUM is the Student Affairs and Welfare portal for the Technical University of Mombasa. The website helps students explore campus life, welfare services, clubs and societies, accommodation, health support, counselling, announcements and the Dean's Office.

**Live demo:** [https://shafynoor99.github.io/karibu-tum-website/](https://shafynoor99.github.io/karibu-tum-website/)

## Screenshots

### Homepage

![Karibu TUM homepage](screenshots/homepage.png)

### Student Life

![Student Life page](screenshots/student-life.png)

### Dean's Office

![Dean's Office page](screenshots/deans-office.png)

### Mobile Homepage

![Karibu TUM mobile homepage](screenshots/mobile-homepage.png)

## Website Sections

- **Homepage** - Student portal introduction, student life highlights and important announcements.
- **Dean's Office** - Office overview, services, staff and contact information.
- **Student Life** - Clubs, societies, sports, recreation and student association activities.
- **Student Services** - Guidance and counselling, hostels, health unit and customer care.
- **Announcements and Events** - University updates, events and downloadable resources.
- **Contact and Support** - Dean's Office contact details and enquiry options.

## Technology

- HTML5
- CSS3
- Vanilla JavaScript
- Python static-site generator
- JSON-based content

There is no framework or server dependency. The generated website can be opened directly from `index.html` or hosted on GitHub Pages or any static web host.

## Local Preview

Open `index.html` directly in a browser, or run a local static server from the project folder:

```powershell
python -m http.server 8000
```

Then visit [http://localhost:8000](http://localhost:8000).

## Editing Content

Website content is stored in `data/content.json`. Update that JSON file, then regenerate every HTML page with:

```powershell
python build.py
```

Python 3.12 or newer is recommended.

For image placeholders and outstanding content, see [CONTENT-TODO.md](CONTENT-TODO.md).

## Project Structure

```text
.
|-- index.html                  # Generated homepage
|-- deans-office/               # Dean's Office pages
|-- student-life/               # Clubs, sports and student association pages
|-- student-services/           # Health, counselling, accommodation and support pages
|-- announcements-events/       # Announcements and events page
|-- contact-support/            # Contact and enquiry page
|-- assets/
|   |-- css/styles.css          # Shared website styles
|   |-- js/main.js              # Shared interactions
|   `-- images/                 # Website images and media
|-- data/content.json           # Editable source content
|-- screenshots/                # README preview images
|-- build.py                    # Static HTML generator
`-- 404.html                    # Custom not-found page
```

## Deployment

The live demo is published with GitHub Pages:

[https://shafynoor99.github.io/karibu-tum-website/](https://shafynoor99.github.io/karibu-tum-website/)

To publish your own copy, push the repository to GitHub and enable GitHub Pages for the repository's main branch.
