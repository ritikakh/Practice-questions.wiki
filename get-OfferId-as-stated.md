Question Pattern:

{offerId1: {
   price: ,
   productName: ,
   unitPrice: ,
   shippingTier
}, offerId2: {
   price: ,
   productName: ,
   unitPrice: ,
   shippingTier
}
}


Answer:

var newObj = mukundObj.items.reduce((acc, currentVal, currentIndex, arr) => {
		if(currentVal.offerId) {
      acc[currentVal.offerId] = {
        price : currentVal.price,
        productName : currentVal.productName,
        unitPrice : currentVal.unitPrice,
        shippingTier : currentVal.shippingTier
      }
    }
    return acc;
}, {});

console.log(newObj);

//Output:

Object
{0EC6B80647CA413CBD357F73AE0FADBE: {…}, 63261ED99141483D93512FABED96D6D6: {…}, 3AAEF437988D4DE68F4191ED7B2BA745: {…}, E889DE2609EA4026B6772797FC189F00: {…}}
0EC6B80647CA413CBD357F73AE0FADBE: {price: 47.91, productName: "Mobil 1 Extended Performance Oil Filter, M1C-251A, 1 count", unitPrice: 15.97, shippingTier: "THREE_TO_FIVE_DAY"}
3AAEF437988D4DE68F4191ED7B2BA745: {price: 50.94, productName: "Mobil 1 Extended Performance Advanced Full Synthetic 5W-20 Motor Oil, 5 qts", unitPrice: 25.47, shippingTier: "TWO_DAY"}
63261ED99141483D93512FABED96D6D6: {price: 49.88, productName: "Mainstays 0.7 cu ft Digital Red Microwave Oven", unitPrice: 49.88, shippingTier: "TWO_DAY"}
E889DE2609EA4026B6772797FC189F00: {price: 19.44, productName: "Mainstays 16" 3-Speed Oscillating Pedestal Fan, Black, FS40-8MB", unitPrice: 19.44, shippingTier: "TWO_DAY"}__proto__: Object