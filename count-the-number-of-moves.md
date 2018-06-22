var a = [123, 435]
var b = [234, 568]
var numberOfMoves = 0;

for(let i = 0 ; i < a.length; i++){
  var x = a[i].toString().split("");
  var y = b[i].toString().split("");
  for(let j = 0; j < x.length; j++) {
    numberOfMoves = numberOfMoves + Math.abs(x[j]-y[j]);
  }
}
console.log(numberOfMoves);