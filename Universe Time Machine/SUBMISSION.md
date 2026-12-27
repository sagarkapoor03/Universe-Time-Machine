# Universe Time Machine
## How far has your light traveled?

Imagine a flash leaving Earth on a day you remember. Who could receive it by today? Universe Time Machine lets a visitor test that question from six stellar distances, then reverse the viewpoint to find out which date in Earth's past is arriving at each star.

### Hackathon pitch

If you sent a flash on your twentieth birthday, how old would you be when a reply came back from Sirius? About 37, even with an instant response.

Students often learn the definition of a light-year without connecting it to what they see in the sky. Universe Time Machine turns that definition into a prediction they can test. Learners send a simulated flash from a date they remember, compare six stars, and discover why receiving a signal and getting a reply take different amounts of time. They can then reverse the viewpoint to see which chapter of Earth's past reaches each star today.

The core activity runs offline in a browser, so a teacher can use it on a classroom projector without accounts. A second challenge changes the time interval to test whether learners can apply the idea to a new example. A future classroom trial could measure how many learners correctly distinguish one-way and round-trip delays before and after the activity.

### What makes this experience personal

The same date connects a visual experiment, a two-way signal calculation, an astronomy assistant and a downloadable Lightprint. A visitor can change one variable at a time and see how the answer changes. No real signal or personal information is sent to the stars.

### First visit and guided demo

Open index.html and choose **Start tour**. Select English or Hindi. Send a simulated flash and drag the slider from 8 to 9 years to see it pass Sirius. Compare Vega, then move from 20 to 25 years to see the same light reach a more distant star. Ask the audience what year of Vega they are seeing today. Use the final screen to open the challenge or try a personal date in My Light.

The tour runs offline. It stores a local flag to remember dismissal when browser storage is available. Its practice timeline leaves the visitor’s date unchanged. To repeat it, choose **Guided tour** below the eight planet cards. Use Tab and Enter for controls, arrow keys on the slider and Escape to leave.

### One-minute challenge demonstration

1. **0–10 seconds** — Open index.html and choose **Play the light challenge**. Ask the audience which stars have received a flash sent 20 years ago.
2. **10–25 seconds** — Select Proxima Centauri, Sirius and Altair. Reveal the answer. Point out that Vega still has five years to wait.
3. **25–40 seconds** — Try the return trip. Pick Proxima Centauri and Sirius. Altair received the flash after 17 years, but its earliest reply takes 34 years in total.
4. **40–55 seconds** — Choose **Trace my light**, then **Try a 20-year example**. Click Vega. The gold marker shows the simulated flash, and the blue star marks the destination.
5. **55–60 seconds** — Close with “Our flash still has five years to go. When we look at Vega tonight, the light we see left about 25 years ago.”

For a longer demo, choose a personal date, ask Nova about a reply and download a Lightprint. The 50-year replay is a separate practice example and leaves the visitor's date unchanged.

### Implementation and scope

The three website files use HTML, CSS, JavaScript, Canvas and browser audio. Extract the archive before opening index.html. No package installation or server is required. The core experience works offline. Live observations, news and original source links require a connection.

Nova combines a small local classifier for planet questions, weighted retrieval from a bilingual guide and deterministic calculations. Its local answers are limited to the provided topics. On Home, choose Earth, then Know Earth to open the bilingual field guide alongside the globe. Change planets to update the guide. Nova detects English, Hindi and Hinglish questions. Hinglish uses local phrases and transliteration. An optional browser model can explain English guide entries and may require a large download. Select a star to replay the light journey above, then choose another star to compare. The application has no cloud chat endpoint. Dates and poster titles stay in the browser.

### Scientific assumptions

One light-year is the distance light travels in a year. For a star at d light-years, the one-way delay is approximately d years. The earliest hypothetical reply takes 2d years. Calculations assume fixed distances, a shared reference clock, an immediate reply and 365.25 days per year. Dates are illustrative estimates. The simulator neither detects life no
r resolves individual events on Earth from another star. Directions and spacing in the Lightprint are artistic, while its distance comparisons use the listed values.

### References

The website's book icon opens data sources and image credits. Examples include NASA's light-year explainer, the Hubble Sirius profile, the NASA DART observation of Vega, and NASA JPL planetary elements.

- https://science.nasa.gov/exoplanets/what-is-a-light-year/
- https://science.nasa.gov/asset/hubble/the-dog-star-sirius-and-its-tiny-companion/
- https://www.nasa.gov/missions/dart/nasas-dart-captures-one-of-night-skys-brightest-stars/
- https://ssd.jpl.nasa.gov/planets/approx_pos.html

### New presentation controls

On Home, choose **60s demo** above the planet cards. Six ten-second stops cover Saturn, Sirius, Vega, sunlight, Andromeda and Lightprint. Pause or advance manually, or press Escape to exit. With reduced motion enabled, the demo starts paused. The personal date is restored at the end.

**Orbit explorer** uses the same estimated planetary longitudes as Live. Select a planet, adjust simulated days per second or choose Today to pause at the current positions. Orbit spacing and body sizes are illustrative.

**Earth history** compares an observer’s distance with dated space milestones. It covers 0 to 100 light-years and does not reconstruct scenes on Earth. The timeline cites NASA records for Apollo 11, Hubble and Webb.

**Galaxy** opens on an animated 3D illustration. Switch to Earth view, face-on or edge-on, or pause and drag the spiral. Infrared and ultraviolet tabs retain the telescope images. The model’s rotation speed and stellar arrangement are illustrative.
