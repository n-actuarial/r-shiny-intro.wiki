Shiny is a bit tricky to debug, since it is not pure HTML, CSS & JS application, instead it mixed with R code as well. Debugging becomes even difficult when you use [shiny modules](https://shiny.rstudio.com/articles/modules.html)

Therefore, I strongly recommend learners to read through the following article:
https://shiny.rstudio.com/articles/debugging.html

Inside this article, there are several techniques, but here only one important technique is highlighted, which is `options(shiny.fullstacktrace = TRUE)`. Because this is so useful, and even worked (most of the time) inside a module.

### TODO: Add showcase of shiny.fullstacktrace