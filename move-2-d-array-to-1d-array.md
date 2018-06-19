var array = [[1, 4, 7], [2, 5, 8], [3, 6, 9]];

var acc = [];

for(let i = 0; i < array.length; ++i) {
	for(let j = 0; j < array[i].length; j++) {
  	acc.push(array[j][i]);
  }
}

alert(acc.join(""));