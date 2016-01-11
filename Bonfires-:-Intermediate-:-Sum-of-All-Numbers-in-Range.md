````js
function sumAll(arr) {
  var min, max, set = [];
  max = Math.max(arr[0], arr[1]); //use Math.max to get the largest value at the stated value
  min = Math.min(arr[0], arr[1]); //use Math.min to get the smallest value at the stated value
  
  //min as the start of iteration and max as the end
  //then push the numbers in an array
  for (var i = min; i <= max; i++) { 
    set.push(i);
  }
  
  //use array.reduce to add all the numbers and store it in total
  var total = set.reduce(function(a,b){
    return a + b;
  });
  
  return total;
}

sumAll([1, 99]);
````