Shiny is a bit tricky to debug, since it is not pure HTML, CSS & JS application, instead it mixed with R code as well. Debugging becomes even difficult when you use [shiny modules](https://shiny.rstudio.com/articles/modules.html)

Therefore, I strongly recommend learners to read through the following article:
https://shiny.rstudio.com/articles/debugging.html

Inside this article, there are several techniques, but here only one important technique is highlighted, which is `options(shiny.fullstacktrace = TRUE)`. Because this is so useful, and even worked (most of the time) inside a module.

## Showcase

Let's say, here is our modularized app

```r
library(shiny)

counterButton <- function(id, label = "Counter") {
  ns <- NS(id)
  tagList(
    actionButton(ns("button"), label = label),
    verbatimTextOutput(ns("out"))
  )
}

counterServer <- function(id) {
  moduleServer(
    id,
    function(input, output, session) {
      count <- reactiveVal(0)
      observeEvent(input$button, {
        count(count() + 1)
        if (count() > 2L)
          stop("Error: It just happens...")
      })
      output$out <- renderText({
        count()
      })
      count
    }
  )
}

ui <- fluidPage(
  counterButton("counter1", "Counter #1")
)

server <- function(input, output, session) {
  counterServer("counter1")
}

shinyApp(ui, server)
``` 

When user clicked the button and counter increment to 3, it immediately prompts the following error message:

```r
Warning: Error in observe: Error: It just happens...
  [No stack trace available]
```

The error message does not seem helpful, and we don't even know where it happens. But when you added this line to the top of your code,

```r
options(shiny.fullstacktrace = TRUE)
```

And 🥁 🥁 🥁 

```r
Warning: Error in observe: Error: It just happens...
  77: h
  76: .handleSimpleError
  75: stop
  74: observe [#8]
  73: <observer:observeEvent(input$button)>
  72: valueFunc
  71: ..stacktraceon..
  70: contextFunc
  69: env$runWith
  68: force
  67: domain$wrapSync
  66: promises::with_promise_domain
  65: withReactiveDomain
  64: domain$wrapSync
  63: promises::with_promise_domain
  62: ctx$run
  61: ..stacktraceoff..
  60: isolate
  59: func
  58: withVisible
  57: f
  56: Reduce
  55: withCallingHandlers
  54: domain$wrapSync
  53: promises::with_promise_domain
  52: captureStackTraces
  51: doTryCatch
  50: tryCatchOne
  49: tryCatchList
  48: tryCatch
  47: do
  46: hybrid_chain
  45: observeEvent(input$button)
  44: contextFunc
  43: env$runWith
  42: force
  41: domain$wrapSync
  40: promises::with_promise_domain
  39: withReactiveDomain
  38: domain$wrapSync
  37: promises::with_promise_domain
  36: ctx$run
  35: run
  34: withCallingHandlers
  33: domain$wrapSync
  32: promises::with_promise_domain
  31: captureStackTraces
  30: withCallingHandlers
  29: shinyCallingHandlers
  28: force
  27: withVisible
  26: withCallingHandlers
  25: domain$wrapSync
  24: promises::with_promise_domain
  23: captureStackTraces
  22: doTryCatch
  21: tryCatchOne
  20: tryCatchList
  19: tryCatch
  18: do
  17: hybrid_chain
  16: flushCallback
  15: FUN
  14: lapply
  13: ctx$executeFlushCallbacks
  12: .getReactiveEnvironment()$flush
  11: flushReact
  10: serviceApp
   9: ..stacktracefloor..
   8: withCallingHandlers
   7: domain$wrapSync
   6: promises::with_promise_domain
   5: captureStackTraces
   4: ..stacktraceoff..
   3: runApp
   2: print.shiny.appobj
   1: <Anonymous>
```

Now, you saw the full call stack, and you can follow the call stack to find out which functions are involved 🕵️ . Most importantly, in `74: observe [#8]`, we saw the root cause is in line 8 of `counterServer`, this is very useful especially when you modules are in separate files.