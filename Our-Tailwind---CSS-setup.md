# Styling `nablaweb-vue`

We use, and should probably stick to using tailwind wherever we can. However since it is just a utility package, it is still defined by some CSS.

## CSS in `nablaweb-vue`
The colors we use are defined in `src/assets/global.css`. These are split into four copies - depending on dark mode / light mode, and classic style / modern style.

The main CSS file in `src/style.css` sets a global background of `bg-brimary` defined by the tailwind setup.

We have (so far) a single global class. This is `.reset-tailwind`, and is used for disabling tailwind styling of rendered markdown, which doesn't work without this tacky solution.

## Colors in `nablaweb-vue`
The config is defined at root, in `tailwind.config.js`. The main palette consists of:

- `neutral`: Background colour for chosen theme
- `neutralish`: Slightly lighter than neutral, used for text fields backgrounds
- `fg`: Foreground, contrasted to neutral. Mainly a text color on top on neutral.
- `white` / `black`: Light mode/Dark mode-independent off-white and off-black.
- light

The composable written as `useTheme` was written to respect the user's theme as much as possible using meta tags, so failing to color `text` as `fg` _should_ be alright. Further,. Testing three conditions is also generally a good idea:

1. Set the Theme to `system`, and flick your local dark mode on and off repeatedly. Does stuff look weird?
2. Set the Theme to `light`, and repeat.
2. Set the Theme to `dark`, and repeat.

From experience what tends to look wierd is scroll-bars, text, and 

The other colors available to the design are
- `primary`: This is what is tied to nabla-blue, and is the most used.
- `secondary`: Tied to nabla-gold, and is second-most used.
- `gray`
- `success`
- `error`
- `pink`
- `blue`: (Actually different from nabla-blue! Use with caution, can contrast with theme.)
- `Red`: (At the moment same as to Error)
- `Green`: (At the moment same as Success)

All of these can be modified by discrete percentile values, as seen in `tailwind.config.js`

Finally, you can throw on a `transition duration-300 ease-in-out` in the class you're defining to make it animate all pretty when the theme changes ;))

## Fonts
Here I'm unsure. Please update if you figure it out.

We have three fonts at the moment. This is how I think they work:
- Poppins: a customizable font we use for most of the site
- Lato: what we use for normal text (I think)
- Zilla Slab: a serifed font for highlights.

We modify these by giving them a weight and a size. Refer to the config for comments on what works where, and please document here in this wiki if you're familiar with how it works.

## Mobile-friendly design
This takes some finicking around, and I encourage you to play around with
```shell
npm run dev -- --host
```
which spits out an IP address and a port you can play with the website on. Supabase won't work in this setup, however it's incredibly useful to see how your pages look both on your big laptop monitor, and on a smaller phone. The difference is drastic.

The site it set up for the content between the header and footer is scrollable when necessary, however we should aim to avoid that. This is done by tailwind [breakpoints](https://tailwindcss.com/docs/responsive-design). So far we've used `m:` only, though this is mostly just because it has worked so far in testing. Tailwind makes mobile design a first-class citizen. Unmodified tailwind classes run on all screens, whereas classes prefixed by `m:` will override these on larger screens. As an example, the classes
```tailwind
<div class="text-center m:text-left"
```
mean that on small screens text will be `text-center`, whereas when text is larger than what is defined as `m` in the tailwind config (768px) text will be aligned left.

PS. I have no idea why node's hosting shell command has four dashes and a space - it's horrible and I hate it.

## Unintuitive situations to test when adding UI
1. Does the device's dark mode / light mode affect the page?
2. Does it overflow on smaller screens?
3. Do images get unruly huge on larger screens?
4. Is text legible on all displays?
Should be all. Good luck!