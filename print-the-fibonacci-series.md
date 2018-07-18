var fib=[];

fib[0] = 0;
fib[1] = 1;
console.log(fib[0]);
console.log(fib[1]);
for(let i = 2 ; i < 8 ; i++) {
	fib[i] = fib[i-1] + fib[i-2];
  console.log(fib[i]);
}


//recursive
function fib(n) {
	if (n <= 1) {
  	return n;
  }
  return fib(n-1) + fib(n-2);
}

console.log(fib(8));