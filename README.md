# Al Haddaf Car Wash — redesign concept (version 2)

A static, single-page site. There is no build step: Vercel serves the files as they are.

- `index.html`: the page, with its styles and scripts inline
- `v540-*.mp4`, `v720-*.mp4`, `v1080-*.mp4`, `v1440-*.mp4`: the scroll film, one clip per step in four sizes; the page picks the size to suit the screen
- `drive-*.mp4`: the car driving in, in the booking band
- `st-*.js`: still photos for each step, used while a clip loads
- `bg-ceiling.jpg`: the garage background behind the pricing section
- `vercel.json`: caching for the clips, photos and scripts

Footage and images are AI-generated from photos of the car.
