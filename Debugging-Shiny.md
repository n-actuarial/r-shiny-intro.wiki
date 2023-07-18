# Identify Bug(s)
## shiny.fullstacktrace

Shiny is a bit tricky to debug, since it is not pure HTML, CSS & JS application, instead it mixed with R code as well. Debugging becomes even difficult when you use [shiny modules](https://shiny.rstudio.com/articles/modules.html)

Therefore, I strongly recommend learners to read through the following article:
https://shiny.rstudio.com/articles/debugging.html

Inside this article, there are several techniques, but here only one important technique is highlighted, which is `options(shiny.fullstacktrace = TRUE)`. Because this is so useful, and even worked (most of the time) inside a module.

### Showcase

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

# Reproduce Bug(s)

## [new.env()](https://stat.ethz.ch/R-manual/R-devel/library/base/html/environment.html) & `<<-`

Most of the time it is not enough to only point out which lines/functions are the source of errors, but we need to reproduce the errors to understand exactly the values of the input and intermediate calculations. It is very difficult to visualize the cause of errors by looking at the code logic only.

This will be simple and straight forward in a standalone R script, but in shiny app, "No". Because of reactive programming, we cannot determine the code execution order and cannot retrieve the variables after app closed. Therefore, we create a new environment using [new.env()](https://stat.ethz.ch/R-manual/R-devel/library/base/html/environment.html) to capture the variables interested when app is running.

Here, using the same example, we will demonstrate this technique:

In the previous demo, we already know the following app has bugs at lines 8 of `counterServer`. Now, we are interested to know what value of `count` is, when it trigger the error.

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
  
  app_env <<- new.env() # Create new env
  
  moduleServer(
    id,
    function(input, output, session) {
      count <- reactiveVal(0)
      observeEvent(input$button, {
        count(count() + 1)
        
        app_env$count <- count() # Store count variable
        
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

Notice we added 2 new lines:
1. `app_env <<- new.env()` to create environment, and 
2. `app_env$count <- count()` to store the `count` variable

Now, we need to re-run the whole app, to simulate the app execution. Click the **Counter #1** button again, until it prompt out error.

![image](https://github.com/n-actuarial/r-shiny-intro/assets/51594799/b679a404-db35-4683-b42a-4b1561290aa0)

After the app exited, stop the app execution by clicking the **stop** button.

![image](https://github.com/n-actuarial/r-shiny-intro/assets/51594799/2eedc6af-61b7-4b14-a6a3-1006bb88cc63)

The environment variables is now existed in our R environment pane, we can inspect the `count` variables as we want.

![image](https://github.com/n-actuarial/r-shiny-intro/assets/51594799/c13848b4-f33b-4f8d-a9a2-a83c84aeeea5)

Let's check the value of `count`!

```r
> app_env$count
[1] 3
```

As such, we can confirm that error happens when `count` is 3, which is logic as 3 is larger than 2, and will trigger the `if` condition:

```r
if (count() > 2L)
  stop("Error: It just happens...")
``` 
