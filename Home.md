# Introduction

**HttpRequester** is a wrapper class of **HttpURLConnection** and an alternative for **HttpClient** deprecated in Android.

It helps you send a http request to web server.
 
 
# Installation

Copy **util/HttpRequester.java** file in **HttpRequester/app/src/main/java** to your **java source directory**.
   　
   　
# How to Use

Example 1. Requesting a html document for 'https://www.google.com?q=hello' with GET method

``` java
HttpRequester requester = new HttpRequester("https://www.google.com?q=hello");
requester.requestGet(new HttpRequester.HttpResultListener()
{
	@Override
	public void onHttpResult(String data, HttpRequester.Error error)
	{
		if (error == HttpRequester.Error.OK)
			Log.v("ASDF", data); // data is a html document for 'https://www.google.com?q=hello'.
	}
});
```
 
 
Example 2. Requesting a html document for 'https://www.youtube.com/results?search_query=hello' with POST method

``` java
HttpRequester requester = new HttpRequester("https://www.youtube.com");
requester.requestPost("search_query=hello", new HttpRequester.HttpResultListener()
{
	@Override
	public void onHttpResult(String data, HttpRequester.Error error)
	{
		if (error == HttpRequester.Error.OK)
			Log.v("ASDF", data); // data is a html document for 'https://www.youtube.com/results?search_query=hello'.
	}
});
```
