Replace URL_HERE with your url

script.js\
`$.get('URL_HERE', function (xml) {`\
`  var json = $.xml2json(xml);`\
`  console.log(json);`\
`  document.getElementById("lynes").innerHTML = "Lynes hat bis jetzt " + json.channel.item.description + " dumme Sprüche rausgehauen.";`\
`});`

HTML\
`<script src="https://ajax.googleapis.com/ajax/libs/jquery/3.4.1/jquery.min.js"></script>`\
`<script src="jquery.xml2json.js"></script>`\
`<script src="script.js"></script>`