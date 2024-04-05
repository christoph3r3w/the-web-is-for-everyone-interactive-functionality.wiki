# Design



### uml-diagram, wireflow, controleflow
![image](https://github.com/christoph3r3w/the-web-is-for-everyone-interactive-functionality/assets/144007933/81185700-9bf3-4965-9bc7-ea3deb1dce6b)



# Build
the goal of this project was to create a way for a user to interact with the site and leave something behind like a comment or a like. I sought out to do so, but i didn't succeed. here is what I have so far.

> this code has nothing to do with the "POST" method. it counts how often a site has been visited, which can be a nice statistic for the user. 
![Screenshot 2024-04-05 001902](https://github.com/christoph3r3w/the-web-is-for-everyone-interactive-functionality/assets/144007933/6842eb9b-8c1a-4a9f-9a92-26f50a4554bb)

### Mobile first
I did utilized the mobile-first approach.

```CSS

body {
    background-color: var(--B-white);
    color: var(--B-black);
    display: grid;
    grid-template-columns:
	[full-start]
    minmax(2rem, auto)
    [ct-start]
    repeat(6, 1fr)
    [ct-end]
    minmax(2rem, auto)
	[full-end];
    grid-template-rows: min-content;
	scrollbar-gutter: stable;
	height: auto;
  
	background-color: rgba(231, 222, 210, 0.485);
	background-color: var(--e-global-color-c6c7b91);	
}
```


> media-queries
```css 

@media (min-width: 520px) {...
@media (min-width: 768px) {...
@media (min-width: 1200px) {...
@media (min-width: 1560px) {...


```
### javascript

I tried to make a menu sidebar. (not finished)
```javascript
const menuBtn = document.querySelector('.menuBtn');
const menu_exit = document.querySelector(".menu_exit");
const sidebar = document.getElementById("sidebar");
const appear = document.querySelector(".appear");

menuBtn.addEventListener('click' ,function(e){
	sidebar.classList.add(appear)
	console.log('went in')
	console.log(e)
});

menu_exit.addEventListener('click',(e)=>{
	sidebar.classList.remove(appear)
	console.log('went out')
	console.log(e)
});


```


# Test
### PE
I tested to see if the website was progressively enhanced in this wiki [Progressive-enhancement](https://github.com/christoph3r3w/progressive-enhancement/wiki/PE-Redpers)

***

### Can I use
https://github.com/christoph3r3w/progressive-enhancement/wiki/PE-Redpers#can-i-use

***

### HTML validator
> I managed to resolve some of the issues.

![Screenshot 2024-04-04 212620](https://github.com/christoph3r3w/the-web-is-for-everyone-interactive-functionality/assets/144007933/675f3289-d9cd-4b91-9d97-c0de52d89990)

![Screenshot 2024-04-04 212636](https://github.com/christoph3r3w/the-web-is-for-everyone-interactive-functionality/assets/144007933/937a2f96-1455-4471-81c2-d3bdbfd397e1)

***

### issues
I had complications with my javascript which resulted in the following issue
https://github.com/christoph3r3w/the-web-is-for-everyone-interactive-functionality/issues/2#issue-2222716427


