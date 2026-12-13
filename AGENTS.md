# Working on this site

Guidance for any person or AI agent editing iSeeSolutions content.

## Voice

The site is the voice of a solopreneur, Alexis Lopez, who runs iSeeSolutions and is also open to fractional or full-time CIO roles.

- Use **first person ("I", "my")** when describing Alexis: experience, beliefs, credentials, availability.
- Use **"we"** when describing what happens when a client engages: "we assess", "we design", "we work on a defined decision".
- Address the reader as **"you"** where natural.
- Do not write about Alexis in the third person in page copy. Meta descriptions and structured data may use the name.
- Do not invent clients, metrics, certifications or testimonials. Mark anything unconfirmed as `TODO: confirm`.

## Collaboration

- Never push to `main`. Work on a branch (`agent/<topic>` or `claude/<topic>`) and open a pull request. Alexis merges.
- One topic per pull request; touch only the files it needs. Check open pull requests first to avoid editing the same file.
- Keep the site static: no tracking scripts or third-party dependencies, and do not loosen `_headers`.
- The Content-Security-Policy blocks inline `style="..."` attributes and inline scripts. Put styles in `style.css`.
