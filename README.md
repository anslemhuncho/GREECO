# GREECO website

The website for **GREECO (Greening Ecosystems in Uganda)**, a nature-based organisation working on conservation, sustainability, climate justice and community restoration projects in Uganda.

It's a static, responsive site with pages for the organisation's work, events, a gallery, volunteering and donations, plus a contact form that emails messages to the team.

## Pages

| Page | What it shows |
|---|---|
| `index.html` | Home page and highlights |
| `about.html` | Who GREECO is and its mission |
| `service.html` | Programmes and services |
| `events.html` | Upcoming and past events |
| `gallery.html` | Photos from the field |
| `volunteer.html` | How to volunteer |
| `donation.html` | How to support GREECO |
| `contact.html` | Contact form |

## Built with

- HTML5, CSS3 (Bootstrap, SCSS) and JavaScript
- PHP with [PHPMailer](https://github.com/PHPMailer/PHPMailer) for the contact form

## Running it

Open `index.html` in a browser for the static pages. The contact form needs a PHP server:

```bash
php -S localhost:8000
```

The form sends mail through Gmail SMTP. Set these on the server (never commit them):

| Variable | Meaning |
|---|---|
| `GREECO_SMTP_USER` | Gmail address that sends the mail |
| `GREECO_SMTP_PASSWORD` | A Gmail app password for that address |
| `GREECO_CONTACT_TO` | Inbox that receives messages (defaults to `GREECO_SMTP_USER`) |

## Credits

Built by Zirimabagabo Anslem and Tusiime Mark. The layout started from a free HTML template; see `READ-ME.txt` and `LICENSE.txt`.
