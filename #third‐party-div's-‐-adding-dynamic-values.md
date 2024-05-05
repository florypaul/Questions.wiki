5. After data loads, replace the #third-party div's text with the product count.
  //.   This div is injected by a third party

// Function to load data asynchronously
function loadData() {
    // Assume this function loads the data and then executes the callback
    // In this example, we're just simulating a delay using setTimeout

        
          setTimeout(function() { var productCount = 10; // Replace 10 with the actual product count

         // Replace the text of the #third-party div with the product count

             `document.getElementById('third-party').innerText = productCount;

       }, 2000); // Simulating a 2-second delay for loading data
     }



// Call the loadData function to load data and update the third-party div
  loadData();
