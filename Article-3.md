# CSS Container Queries: What Are They And Why Should We Care?

## Introduction

CSS Container Queries are an exciting new feature in web development that brings significant improvements to CSS. Instead of styling based on the size of the screen, container queries allow us to style elements based on their own size. This opens up a world of possibilities for web designers and developers, making it a highly anticipated advancement.

## What Are Container Queries?

Container queries are an extension of the familiar media queries in CSS. While media queries let us apply different styles based on the screen size, container queries let us apply styles based on the size of a specific element. This means that elements can now adapt their styles based on their own dimensions and constraints.

### Container Queries (@container)

To use container queries, we have a new selector called `@container`. We can apply CSS styles to an element using this selector, and the styles will depend on the element's width, height, and aspect ratio. The `@container` rule is similar to the existing `@media` rule but checks the container's conditions instead of the viewport.

### Container Query Sizing Units

Container queries also introduce new sizing units that we can use in CSS. Instead of using percentages or viewport sizing, we can now use `cqw`, `cqh`, `cqi`, `cqb`, `cqmin`,  and `cqmax`. Personally I've most used the `cqw` and `cqh` units, which are the container's width and height, respectively.

## How Do Container Queries Compare To Media Queries?

Media queries are great for responsive design, as styles change based on the screen size. However, they have limitations when it comes to elements that dynamically adjust their size based on their containers.

Container queries overcome these limitations by focusing on the element itself. This allows elements to intelligently adapt their styles based on their container's size. It opens up exciting possibilities for creating truly responsive components that can adjust their styles based on the available space.

## Code Example

When it comes to container queries, what I'm mostly a fan of is it's sizing units. Let me show you an example of how container query sizing units can be useful.

Lets build an HTML component first: 

```html
<figure>
    <img src="https://unsplash.it/1920/1080" alt="null" />
    <figcaption>
    <h3>Resize me!</h3>
    <p>
        Door container query sizing te gebruiken kan je elementen, zoals
        tekst, relatief aan de container laten scalen. Super cool.
    </p>
    </figcaption>
</figure>
```

This figure element contains an image and a caption. My goal is to have the caption centered on the image and have the text scale responsively.

If I were to use percentage units for this the result would look as follows:

![](images/query-1.gif)

The text doesn't scale with the image, which is not what I want.

That's where container query sizing units come in. I can use the `cqw` unit to scale the text relative to the image's width. This way, the text will always be centered on the image and scale with it.

```css
figure {
	max-width: 40rem;
	aspect-ratio: 16 / 9;
	resize: horizontal;
	overflow: hidden;

	display: grid;
	place-items: center;

	position: relative;
    /* Here is the magic */
	container-type: inline-size;
}

...

main section > figure > figcaption > h3 {
	font-size: 5cqw;
}

main section > figure > figcaption > p {
	font-size: 2.5cqw;
}
```

Using the above CSS, the result looks as follows:

![](images/query-2.gif)

Perfect!

## Conclusion

CSS Container Queries are a game-changer in web development. They provide a much-needed feature for creating responsive designs at the component level. With container queries, we can build user interfaces that intelligently adapt to various container sizes. Although browser support for container queries may still be limited at the moment, they hold immense potential for improving web design and development. As browser support improves, container queries will become an essential tool in every developer's toolkit.

## Sources

- [MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_container_queries)
- [Web.dev](https://web.dev/cq-stable/)
- [SmashingMagazine](https://www.smashingmagazine.com/2021/05/complete-guide-css-container-queries/)
- [LogRocket](https://blog.logrocket.com/css-container-queries-guide/)