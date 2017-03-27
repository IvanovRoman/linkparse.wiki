Welcome to the linkparse wiki!
 My first parse in js. This open source code:

var elems = document.getElementsByTagName('h2');
for (var i = 0; i < elems.length; i++) {
        var names = elms[i].getElementsByTagName('a');
		for (var j = 0; j < 1; j++) {
		   console.log(names[0].href);	
                  }
}
