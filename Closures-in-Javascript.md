Question 2: Javascript closures


function a(b) {
	return function (c) {
  	return b + c;
  }
}

console.log(a(2)(3))