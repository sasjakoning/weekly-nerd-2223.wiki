# Using Rive To Create Animations For The Web

## Introduction

Ever since I've started designing and developing for the web, I've been enamored with the idea of creating animations for the web. I've always been fascinated by the idea of bringing art and design to life be it through 2D frame by frame, tweening, bone-based animation, or 3D animation.

An animation for the web can be as small as a simple hover state or as big as a full-blown interactive experience. The possibilities are endless.

## How can I create animations for the web?

There are several ways to create animations for the web. I'll list a couple below:

### CSS

One of the best ways to animate for the web is by using CSS. CSS is a native web technology that allows you to style and animate elements on the page. why install all sorts of libraries and frameworks when you can do it natively? CSS animations are awesome to use for simple animations like hover states, loading animations, and more. While there are some nerds around that can create entire animated artworks using CSS, for more complex animations CSS may not be the best option.

### Lottie

Lottie is a well known library that allows you to use After Effects animations on the web. This means that you can create your artwork in a (most commonly) vector program such as Adobe Illustrator, animate in in Adobe After Effects and implement it on the web using Lottie. Lottie uses SVGs to animate your artwork. This means that your artwork will be crisp and sharp on any screen size. Besides, Lottie is a very lightweight library, which means that your animations will load very quickly.

One problem I personally have with Lottie is the amount of tools needed to create an animation. You'll first need a design tool like Illustrator or Figma, then you'll export the design to After Effects, animate it, install a plugin (Bodymovin) to export it to JSON, and then you'll need to implement it on the web. This is a lot of work for a simple animation. Besides, Adobe tools are very expensive and often delivers a bad user experience.

### Rive

Rive is a relatively new player in the animation game. It was originally founded by [Luigi Rosso](https://www.linkedin.com/in/luigirosso/) and [Guido Rosso](https://www.linkedin.com/in/guidorosso/) back in 2016. Rive is a design and animation tool that allows you to create animations for the web, mobile, and desktop. It has some things going for it that make Rive a great tool to use, perhaps even better than Lottie.

- Rive is a cross-platform tool. This means that you can create animations for the web, mobile, and desktop all in one place.
- Rive has it's own editor. Which means that you don't need to use any other tools to create your animations. You can create your artwork, animate it, and export it to the web all in one place.
- In Rive you can animate using bones and meshes, which means that you can create more complex animations.
- You can create multiple artboards within one file and nest them into each other to create complex, duplicated animations. Nested artboards also means that when you need to edit something, you only need to edit it once and it will be updated everywhere.
- One of the biggest things the Rive editor has going for it is the State Machine and Listeners. This is a way to create complex animation interactions without having to write any code. You can make animations react to hover states, clicks, and more. This is a great way to create interactive animations for the web.
- Rive uses the `<canvas>` element to render animations. This means that your animations will be crisp and sharp on any screen size. Besides, Rive is a very lightweight library, which means that your animations will load very quickly.
- Rive is free to use for up to three files.

<img src="images/rivevslottie.webp" width="100%">

[Rive.app](https://rive.app/blog/rive-as-a-lottie-alternative)

## Which one should I use?

Which tool you should use depends on your needs. If you're looking to create simple animations like hover states, loading animations, and more, CSS is the way to go. If you're looking to create more complex animations, Lottie and Rive are great options. 

In the end I'd say it's a matter of personal preference.

## Sources

- [Rive.app](https://rive.app/)
- [Rive.app Blog](https://rive.app/blog/)
- [LottieFiles](https://lottiefiles.com/)
- My giant brain