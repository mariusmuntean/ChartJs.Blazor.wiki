Here's a few instructions to quickly get started with ChartJs.Blazor

1. Create a new Blazor project: In the New Project Dialog choose Visual C# -> Cloud -> ASP.NET Core Web Application, give your project a nice name and in the dialog that pops up select any of the Balzor projects flavors. Let's say you went with the simplest one, without any backend project.

2. Reference the ChartJs.Blazor NuGet package. Here's the link: https://www.nuget.org/packages/ChartJs.Blazor/

3. Now you need to help VS a bit by adding this line `@addTagHelper *,ChartJs.Blazor` to _ViewImports.cshtml.

4. Add the following lines to _wwwroot/**index.html**_ (in the body tag):

    _it is perfectly fine to reference bootstrap-native.min.js from a CDN, but I'm referencing it from wwwroot_
    
    `<script src="css/bootstrap/bootstrap-native.min.js"></script>`
    `<script src="//cdnjs.cloudflare.com/ajax/libs/Chart.js/2.7.2/Chart.min.js"></script>`
    `<link rel="stylesheet" href="//cdnjs.cloudflare.com/ajax/libs/highlight.js/9.12.0/styles/default.min.css">`
    `<script src="//cdnjs.cloudflare.com/ajax/libs/highlight.js/9.12.0/highlight.min.js"></script>`
    `<script src="_content/ChartJs.Blazor/ChartJsInterop.js" type="text/javascript" language="javascript"></script>`

5. Finally create the chart and give it some data to display:

5.1 In one of your pages, create one of the supported charts by adding this line anywhere (but outside the @functions block): `<ChartJsBubbleChart ref="bubbleChartJs" Config="@bubbleChartConfig" Width="600" Height="300"/>`

5.2. Give your chart some data to display. All chats have a type safe Config property which is used to configure the chart and to provide the data to display. A good place to do this is the `OnInit()` method. Here's a Config example:

        bubbleChartConfig = bubbleChartConfig ?? new BubbleChartConfig
        {
            CanvasId = "myFirstBubbleChart",
            Options = new BubbleChartOptions
            {
                Text = "Sample chart from Blazor",
                Display = true,
                Responsive = true,
                Title = new OptionsTitle {Display = true, Text = "I R TITLE"},
                Tooltips = new Tooltips {Mode = Mode.point},
            },
            Data = new BubbleChartData
            {
                Animation = new Animation {Duration = 0},
                Datasets = new List<BubbleChartDataset>
                {
                    new BubbleChartDataset
                    {
                        BackgroundColor = ColorUtil.RandomColorString(),
                        Label = "1'st dataset",
                        Data = new List<BubbleData>
                        {
                            new BubbleData {x = 1, y = 1, r = 5},
                            new BubbleData {x = 2, y = 1.9, r = 5},
                            new BubbleData {x = 3, y = 3, r = 6}
                        },
                        BorderWidth = 1,
                        BorderColor = "#ccddee"
                    },
                    new BubbleChartDataset
                    {
                        BackgroundColor = ColorUtil.RandomColorString(),
                        Label = "2'd dataset",
                        Data = new List<BubbleData>
                        {
                            new BubbleData {x = 1, y = 3, r = 9},
                            new BubbleData {x = 2, y = 2.1, r = 7},
                            new BubbleData {x = 3, y = 1, r = 3}
                        },
                        BorderWidth = 0,
                        HitRadius = 3,
                        Radius = 3,
                        HoverRadius = 5,
                        HoverBackgroundColor = "#f06384",
                        HoverBorderColor = "#f06384",
                        BorderColor = "#aabbcc"
                    }
                }
            }
        };

6. Run the Blazor app and marvel at the beauty of ChartJs.Blazor.

Hint: Say you want to add some Javascript handlers. Put your Javascript file in the wwwroot folder and reference the Javascript file in the index.html, like you did in step 4. Look at one of the "Legend" samples.

Hint: Here's a super easy Bubble Chart sample: https://github.com/mariusmuntean/ChartJs.Blazor/tree/master/samples/Demo1/NuGet.Demo1

**Pro Tip**: currently the chart might disappear if you navigate away from it and then come back. My remedy is to just call the chart's `Reload()` method in the page's `OnAfterRender()` method. A PR that fixes this permanently would make me very happy.

**Pro Tip 2**: Read the Chart.Js documentation to understand how each chart works. Here's the link: https://www.chartjs.org/docs/latest/charts/line.html

**Pro Tip 3**(Shameless plug :D ): did you know that I took it upon myself to host the samples project just for you? You can play with the JSON shown under each chart and watch the chart update. I even bought a domain. Here you go: https://www.iheartblazor.com/



