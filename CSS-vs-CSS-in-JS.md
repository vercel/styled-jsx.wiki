# CSS vs CSS-in-JS

This blog post describes the advantages of disadvantages of using CSS and CSS-in-JS in the context of component systems such as React+JSX.

It explains where `styled-jsx` fits in this world and how to use it.

## Background

A few weeks ago I tweeted about using CSS directly from JavaScript:

<img src="http://i.imgur.com/OsOLNDA.png" width="400" />

For those not familiar, CSS in JS is the idea that you can generate `<style>` tags by writing JavaScript. An example from [Next.js](https://github.com/zeit/next.js) (which uses [glamor](https://github.com/threepointone/glamor)) would be:

```js
import css from 'next/css'
export default () => (
  <div className={red}>This is red</div>
)
const red = css({
  color: 'red',
  ':hover': { color: 'blue' }
})
```

Many people agreed, but some brought up valid concerns, which I want to address in this article. Notice that I specifically said "*a* big advantage", because I think the technology has advantages, but also tradeoffs.

The chief advantage is that whatever technologies you're likely to implement to make writing JavaScript more productive, error-free, nice-looking, etc get automatically applied to your "CSS", since it's just JavaScript.

I then showed an example of [typestyle](https://github.com/typestyle/typestyle), which uses TypeScript to yield CSS autocompletion:

<img src="https://raw.githubusercontent.com/typestyle/typestyle.github.io/source/public/images/autocomplete.gif" />

The same autocompletion capabilities that work for the rest of your JavaScript (class methods, function signatures, return values…), also apply to CSS. Wonderful!

Other examples include:

1. Linting to make all the "CSS" look the same? Same as linting every other object + function call.
2. Ensuring that you always reference valid rules? Same as not referencing any inexistent variables.
3. Grouping rules so that they're bundled into logical groups or "sheets"? JavaScript modules and `import`.

All of this can be done to CSS as well, but you're essentially doing double the work. You're doing double the work when setting up the project's linters and config, but also the computer is parsing and analyzing two distinct languages. 

But beyond this, a fundamental advantage of this technique is that we're able to _isolate_ the CSS to only impact the places where it's defined. 

A common problem with CSS is that it's been historically very difficult to _scope and modularize_, and this technique gives us that for free. 

In most CSS-in-JS implementations, there's no concept of "selectors", so there's no way you can end up _accidentally applying styles to elements you didn't intend to select_!

## On the other hand…

The CSS syntax, however, makes things much much easier to write!

Consider this example in CSS in JS:

```js
import css from 'next/css'
const blog = { posts }) => (
  <div className={ styles.posts }>{
    posts.map(({ title, text }) => (
      <div className={ styles.post }>
        <h1 className={ styles.title }>{ title }</h1>
        <div class="body">{ text }</div>
      </div>
    ))
  }</div>
)
const styles = {
  posts: css({ /* … */ }),
  post: css({ /* … */ }),
  title: css({ /* … */ }),
}
```

so far so good. Now let's say you want to make the last post's background gray, and its heading pink

A designer can do this in 2 seconds:

```css
.posts .post:last-child {
  background: gray
}

.posts .post:last-child h1 {
  color: pink
}
```

A developer has to invest 2 hours and in that process get distracted reading 3 thinkpieces about functional programming languages. First, we have to add an `i` variable to the loop to track the number of iterations:

```
posts.map(({ title, text }, i) => (
```

Then we have to add a new class to the post, which contributes to our markup being harder to read. A simple div now takes up 3 lines:

```
import classNames from 'classnames'
/* … */
<div className={classNames(
  styles.post,
  (i === posts.length - 1) && 'lastPost'
)})
```

But wait, the h1 inside that last post is also special, so we put in another class!

```
<h1 className={classNames(
  styles.title,
  i === posts.length && 'lastPostHeading'
)}>{ title }</h1>
```

Our beautiful little markup went from:

```
const blog = { posts }) => (
  <div className={ styles.posts }>{
    posts.map(({ title, text }) => (
      <div className={ styles.post }>
        <h1 className={ styles.title }>{ title }</h1>
        <div class="body">{ text }</div>
      </div>
    ))
  }</div>
)
```

to

```
const blog = { posts }) => (
  <div className={ styles.posts }>{
    posts.map(({ title, text }, i) => (
      <div className={classNames(
        styles.post,
        (i === posts.length - 1) && 'lastPost'
      )})
        <h1 className={classNames(
          styles.title,
          i === posts.length && 'lastPostHeading'
        )}>{ title }</h1>
        <div class="body">{ text }</div>
      </div>
    ))
  }</div>
)
```

_Cue thoughtleaders arguing that "you get used to it", "it's not that bad", "at least it's explicit", "it's not error prone like your CSS", etc_

`styled-jsx` is an _alternative_ to CSS-in-JS that retains the ability to use CSS and makes sure that it's _completely isolated_ to each component.

The code above would look like this:

```
const blog = { posts }) => (
  <div className="posts">{
    posts.map(({ title, text }) => (
      <div className="post">
        <h1 className="title">{ title }</h1>
        <div class="body">{ text }</div>
      </div>
    ))
  }</div>
  <style jsx>{`
    .posts .post:last-child {
      background: gray
    }
    
    .posts .post:last-child h1 {
      color: pink
    }
  `}</style>
)
```

That's it. Classes are back. Dev tools work better. User JS and CSS (e.g.: chrome extensions, [cheerio](https://github.com/cheeriojs/cheerio)-based scripts) work again. To learn about how it works behind the scenes, head to the [README](https://github.com/zeit/styled-jsx).

On the flip side, if you write `.possssts` instead of `.posts` your code will still compile, even though it's an error. If you come up with a weird way to style your CSS, your linter won't complain. Your classes and properties won't autocomplete. These are all solvable, potentially, but you don't get them for free like with CSS-in-JS.

`styled-jsx` will be bundled with [next](https://github.com/zeit/next.js) as an **alternative** to CSS-in-JS. Alternatives are good, and people should be able to pick their tradeoffs.

Want to learn how to use it in any React project? Head to this guide.