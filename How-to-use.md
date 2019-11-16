script.js
> $.get('https://zapier.com/engine/rss/2184403/lynes/', function (xml) {
>  var json = $.xml2json(xml);
>  console.log(json);
>  document.getElementById("lynes").innerHTML = "Lynes hat bis jetzt " + json.channel.item.description + " dumme Sprüche >rausgehauen.";
>});


`json
$.get('https://zapier.com/engine/rss/2184403/lynes/', function (xml) {
  var json = $.xml2json(xml);
  console.log(json);
  document.getElementById("lynes").innerHTML = "Lynes hat bis jetzt " + json.channel.item.description + " dumme Sprüche rausgehauen.";

});
`