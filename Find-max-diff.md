var arr = [3,4,1,6,7,10,12];

function findMaxdiff(arr) {
//method 1
/* let diff = 0;
for(var i = 0; i < arr.length ; i++) {
  for(var j = i+1; j < arr.length ; j++) {
    if(arr[j] - arr[i] > diff) {
      diff = arr[j] - arr[i];
    } 
  }
}
console.log(diff); */

//method 2
/* var arr = arr.sort((a , b) => a - b);
console.log(arr);
diff = -1 * (arr[0] - arr[arr.length - 1]);
console.log(diff);
}; */

// method 3

}


findMaxdiff(arr);