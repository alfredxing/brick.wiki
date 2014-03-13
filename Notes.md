### Font catalogue
The font catalogue and preview can be found at [the website](http://brick.im). It's currently preview-only, but a URL builder will probably be coming soon.

I can't guarantee that all available fonts will be on the site, so for an exhaustive list, see the [catalogue file](https://github.com/alfredxing/brick/blob/master/cat.json).

### CDN
> ***Note***:  
> I'm currently in contact with [Fastly](https://www.fastly.com), a leading CDN provider, and they have agreed to sponsor the project as we launch. I'll be posting updates on that soon!

Brick uses a small CDN when downloading fonts (the CSS generation is not served from a CDN), selecting the closest server based on the user's IP (using [MaxMind's GeoIP database](http://www.maxmind.com)).
#### Server List
- `sea.cdn.brick.im`: Seattle, WA, United States; also the CSS server

#### Server sponsoring
Want to help out by sponsoring a server? Please contact me [by email](http://get.brick.im/email).