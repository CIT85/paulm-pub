# Pink Floyd Fan Tribute Website

**Description:**
This website will explore the history and evolution of Pink Floyd, with special attention to the creative period that has influenced me most. I want to examine how the band responded to the social and cultural pressures of their time, creating art that spoke to their audience while remaining meaningful to listeners today.

**Key Facts/Inspiration:**
1. Personal connection - The music of Pink Floyd has become a part of my own emotional journey allowing me to look deeper into myself and the world around me.
2. Innovative sound design - The band used pioneering techniques like synthesizers, tape loops and experimental recording to shape entire genres.
3. Emotional resonance - The music has always allowed me to slow down and internalize the world around me. The space their sound creates blocks out the noise of the world creating a calm safe place where I can relax and wind down.

## Page 1: Home
```html
<h1>Echoes of a Lifetime: A Tribute to Pink Floyd’s Timeless Sound</h1>

<div>
    <p>Pink Floyd’s music has been woven into my life for decades — not just as songs, but as emotional landmarks. Their sound became a companion during the moments when I needed to look inward, helping me understand myself and the world with a clarity I didn’t know I was missing. Every album, every track, every lingering note has shaped my own journey, guiding me through reflection, discovery, and growth.</p>

    <p>Back in their prime, I watched them redefine what music could be. They weren’t just performing; they were building entire sonic worlds. Their innovative use of synthesizers, tape loops, and experimental recording techniques didn’t just push boundaries — it erased them. Pink Floyd didn’t follow genres; they created them, leaving behind a legacy that still feels ahead of its time.</p>

    <p>Even today, when I revisit their albums, I’m reminded of how boldly they explored sound and emotion. Their music continues to inspire new generations, proving that true innovation never fades. Pink Floyd remains a testament to what happens when creativity meets courage.</p>

    <ul>
        <li>Personal connection — Their music became part of my emotional journey, shaping how I see myself and the world.</li>
        <li>Innovative sound design — Synths, tape loops, and experimental recording defined entire genres.</li>
        <li>Enduring influence — Their techniques and themes still echo through modern music and culture.</li>
    </ul>
</div>
```

## Page 2: About
```html
<h1>About Pink Floyd: A Legacy That Still Breathes</h1>

<div>
    <p>I was lucky enough to witness Pink Floyd during the height of their creative power — a time when their concerts felt less like performances and more like journeys into the unknown. Their music didn’t just fill the air; it created a space where the noise of the world faded away. Even now, decades later, that feeling hasn’t changed.</p>

    <p>The emotional resonance of their sound is something I’ve carried with me throughout my life. Whenever the world feels overwhelming, their music gives me room to slow down, breathe, and reconnect with myself. The atmosphere they created — spacious, thoughtful, and deeply human — still offers a safe place where I can unwind and let the weight of the day dissolve.</p>

    <p>Pink Floyd’s legacy isn’t just about groundbreaking albums or unforgettable performances. It’s about the way their music continues to touch people, offering comfort, introspection, and a sense of belonging. Their sound remains a sanctuary, just as powerful now as it was when I first heard it.</p>

    <ul>
        <li>Emotional resonance — Their music creates a calm, reflective space that blocks out the world’s noise.</li>
        <li>Atmospheric soundscapes — Expansive, immersive audio environments that feel almost cinematic.</li>
        <li>Timeless artistry — Their work still speaks to listeners across generations.</li>
    </ul>
</div>
```

## AI Session Link
[AI Share Link, Pink Floyd Home & About Contnet](https://copilot.microsoft.com/shares/QMrLMRm4NuJR8CrvxTvfU)

## Week 4: Design & Layout

### Color Palette:

- <span style="display:inline-block;width:15px;height:15px;background-color:#0E1B2E;border-radius:50%;vertical-align:middle;margin-right:6px;border:1px solid rgba(255,255,255,0.2);"></span>**Primary:** `#0E1B2E`
- <span style="display:inline-block;width:15px;height:15px;background-color:#1E4CA6;border-radius:50%;vertical-align:middle;margin-right:6px;border:1px solid rgba(255,255,255,0.2);"></span>**Accent:** `#1E4CA6`
- <span style="display:inline-block;width:15px;height:15px;background-color:#BAC6CD;border-radius:50%;vertical-align:middle;margin-right:6px;border:1px solid rgba(0,0,0,0.2);"></span>**Text:** `#BAC6CD`

#### Color Choice Summary:
The colors I chose were actually directly related to the Division Bell, but that's not specifically why I chose them. Thinking about the other albums as a theme base I really wanted to use colors that would blend with Meddle or Wish You Were Here, but any colors associated with those albums seemed too "harsh", especially when trying to add contrast. The blues I chose should allow me to add contrast where necessary and keep the vibe of the website calm and quiet.

### Font Stack:
1. 'Arnold Bocklin', 'Bocklins Universe', 'Cooper Black', sans-serif (Primary)
2. Futura, 'Century Gothic', 'Trebuchet MS', sans-serif (Conserative fallback)

#### Font Stack Choice:
I wanted to create a late 60's early 70's vibe with the fonts. I engaged AI to give me several examples of fonts I could use to create this. The first one I chose if very stylized and my become "too much". Its unlear yet if it fits in with how my content will ultimatly be created. I selected a second more conserative font family as a fallback in case I end up not liking the first one I chose.

## Week 5: Accessibility & Layout

## Acessibility:
Switching from hard font size setting like ```font-size: 20px;``` to ```font-size: 1.25rem;``` allows you to "scale" your fonts as the browser window expands and contracts. This will maintain the look and feel of your content regardless of what platform or personal settings the user has. This will also allow proper formatting and scaling when viewing the content on desktop or mobile platforms.

## Box Model:
Padding and margin are both part of the CSS box model. Padding is the space directly around your content, while margin is the space outside the border of your content. In my specific ```cta-box``` I first used padding to give the content space around the inside of the box pushing it away from the edges. I then used margin to add space around the box so that "other" page content did not crowd it.

### Box Model Example:
```text
+---------------------------------+
| MARGIN                          |
|  +---------------------------+  |
|  | BORDER                    |  |
|  |  +---------------------+  |  |
|  |  | PADDING             |  |  |
|  |  |  +---------------+  |  |  |
|  |  |  |    CONTENT    |  |  |  |
|  |  |  +---------------+  |  |  |
|  |  +---------------------+  |  |
|  +---------------------------+  |
+---------------------------------+
```
## Week 7 Engineering Notes
I am looking at ```.album-grid .album-card h2{}```, I looked in devtools and its specificity is (0,2,1). I added a third layer of specificity after inspecing the element in dev tools. I had originally only set this formatting with ```.album-card h2{}```, giving it a score of (0,1,1) making it equal with other h2 elements and potentially causing conflicts and un-planned results. I added the third layer to increase the specificity score so now this styling will only be on the specific items under ```.album-grid```. This also allows the default global settings to be replaced with what I want.

## Week 8 Engineering Notes
1. The reason to put the breakpoint at 700px is to serve the content onto mobile platforms. Typically the viewport on mobile platforms starts around 700px. This allows us to control how our content looks on mobile vs desktop browsers.
2. Removing the default margins from the ```<ul>``` allows the image and the list in the flex to line up better. Setting the margin and padding to 0 allows the content to use up the space that is added to the list by default.
3. Using the nested media query inside specific selectors allows the effect to happen on that specific selector only. If it was simply added to the CSS it would be a global behavior and apply to all things.

# w9 - Finale: The "Full Site" Showcase

## Week 9 Sub Pages:

I am making two new pages. The first is a band biography page that will highlight the band members along with some interesting facts. The next page will be a summary of an interesting concert where they performed without an audiance. These pages will expand the content of the original pages and flesh out more of the content.