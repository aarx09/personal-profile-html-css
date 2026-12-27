# Aaryan Das · Personal profile

I study computer science at KIIT University. This one-page profile introduces three projects I’m working on or planning, from campus reminders to a rescue rover.

Open [index.html](index.html) in a browser after downloading the repository. The page uses only HTML and [CSS](style.css), and all the images and fonts are included.

## Finished page

![Aaryan’s profile with a developer illustration, three project cards and a contact form](personal-profile.jpg)

## CSS box model

I inspected the Notice Sync card (`article.project.notice`) in the Elements panel of Eruda DevTools. At the width shown, its content measured about 304.8 × 213.8 pixels. Each side had 25.6 pixels of padding and a 1-pixel border. The card had no margin, so the space between cards came from the grid’s `gap`.

![Eruda DevTools highlights the Notice Sync article and displays its margin, border, padding and content dimensions](box-model.jpg)

## How the page works

- The navigation links jump to sections within the page. A single `h1` introduces the profile, `h2` headings introduce the projects and contact form, and each project has an `h3`.
- The stylesheet uses element selectors such as `body`, class selectors such as `.project`, and ID selectors such as `#contact`. A media query stacks the project cards on phones.
- The form has labelled text, email and URL inputs plus a message area. Try an invalid email or a message shorter than ten characters, then select **Check message**. The browser checks the fields locally. The demo does not send or save messages.

## Reflection — What happens when I type a URL?

When I type a URL and press Enter, my browser reads the address and checks whether it can use a cached copy of the page.
If it needs to reach the server, it usually uses DNS to find the IP address for the domain.
For an HTTPS page, the browser establishes a secure connection and sends an HTTP request for the page.
The browser reads the HTML response, builds a tree of the page’s elements and requests resources such as my stylesheet, fonts and illustrations.
It then applies the CSS, calculates the size and position of each element and paints the page on my screen.

## Credits

The illustrations were generated for this profile. The [DM Sans font licence](assets/OFL.txt) is included with the font files. Eruda was used only to inspect the layout during development.
