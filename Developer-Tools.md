Since Shiny internally translates R code to HTML, as such, it is not easy to know whether our R code creates elements which match our expectation in the browser.

To know that, we have to visualize the elements in browser, and inspect its HTML, CSS & JS for debugging in R.

In this section, we show an example using Chrome

![image](https://user-images.githubusercontent.com/51594799/156095923-5743b26d-a2fe-40f7-b212-6146c7f2982a.png)

In the above image, lets say, we want to inspect **Create new page** text, and modify it to align center. First, we need to inspect this element.

![image](https://user-images.githubusercontent.com/51594799/156096374-8b93c057-6c19-4fbc-87eb-0f9839f3fa20.png)

Right click on the element, and choose `Inspect`

![image](https://user-images.githubusercontent.com/51594799/156096657-aed6c9eb-1982-4815-ab9f-611e60cac2e8.png)

The **Create new page** element is actually a `h1` tag in html, and on the right side, we observed its CSS. To achieve our objective, we can modify these CSS

![image](https://user-images.githubusercontent.com/51594799/156096910-bb74bdc5-0a27-4a9f-a2ad-40f3b4367e65.png)

Finally, by adding `text-align: center;` to its CSS, we made it center aligned!

This is important when our shiny app elements or behaviors does not work as our expected, we have to debug it in the browser

