The following will show you how to develop and test the RabbitMQ Extension locally with C# functions in Visual Studio

## Prerequisites
Make sure you've installed [Visual Studio](https://visualstudio.microsoft.com/vs/).

## Creating a Function
1. In Visual Studio, select **File > New > Project**.
2. Search for and select the **Azure Functions** template, then select **Next**.
3. Fill in the project and solution names, then click **Create**.
4. In "Create New Azure Functions Application", choose **Empty**, then click **Create**.

## Using the RabbitMQ Extension
1. In the Solution Explorer of your project, right click on the project name. Go to **Manage NuGet Packages**.
2. Search for the package **Microsoft.Azure.WebJobs.Extensions.RabbitMQ** and install it.
3. Now we can start developing functions!

