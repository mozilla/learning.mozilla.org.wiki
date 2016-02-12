# Fira Sans
Fira Sans is Mozilla's official typeface. It is important to note that we should limit the number of weights we use on a page to keep the load down.

![](http://www.carrois.com/wordpress/wp-content/uploads/2015/03/Fira4-0_150312_splash.svg)

[Download Fira 4.1](http://www.carrois.com/fira-4-1/)
[Fira on Github](https://github.com/mozilla/Fira)

# Fallback typefaces
We have selected a few fallback fonts so the typography will degrade predictably or more gracefully.
<img width="884" src="https://cloud.githubusercontent.com/assets/2492510/13016890/510d253e-d176-11e5-842a-0fff2f082d1c.png">

    @font-face {
      font-family: "Fira Sans", Helvetica, Arial, sans-serif;
      src: local("____"), local("____"), url("___") format("___");
    }

# Page elements
## Hero Heading
    .hero-unit h1 {
      font-size: 45px
      font-weight: 600;
      letter-spacing:-0.5px
      line-height: 50px;
      text-align: center;
      text-shadow: 0px 2px 1px rgba(0, 0, 0, 0.6) 
      color: #FFF;
    }
## Hero Subheading
    .hero-unit h2 {
      font-size: 26px
      font-weight: 200;
      line-height: 35px;
      text-align: center;
      text-shadow: 0px 0.2rem 0px rgba(0, 0, 0, 0.6)
      color: #FFF;
    }

## H2
## H3
## Subheads (introductory text)
## Body copy