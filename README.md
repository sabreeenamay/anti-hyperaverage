# anti-hyperaverage
making the least hyperaverage ui components possible


## Client feedback studio

A playground for pushing ordinary React components away from the default look. Drag the feedback sliders on the left and a submit button, dropdown, modal, search bar, toggle and card restyle live on the right.

### Run it

Open `index.html` in a browser. There is nothing to install or build. It loads React and its fonts from public CDNs, so it needs an internet connection.

### Controls

- **Feedback**: less/more sliders for fun, enterprise, bold and playful. They blend together. Double-click a slider to return it to the middle. A client seed rolls a random, repeatable combination.
- **Tokens**: the raw values behind the current look (colour, type, shape, depth, spacing, motion). Any value set here overrides the sliders.
- **Components**: choose which components are shown.
- **Export**: copy the current style as one dependency-free React file, or as JSON tokens for an agent.

### Changing what a slider does

Each slider is one entry in the `DIRS` array in `index.html`. Its `d` object lists how far each token moves at full "more"; "less" applies the same amounts in reverse.
