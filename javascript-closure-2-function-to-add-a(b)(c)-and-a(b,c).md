function sum(a,c) {
	if(c !== undefined) {
  	return a + c;
  }
	return function (c) {
  	return a + c;
  }
}

console.log(sum(3,4));
console.log(sum(13)(4));