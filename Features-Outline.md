```js
Spots: 
  Create: 
    * Only signed in users can create a spot 
    * After creating a spot, the user will be navigated to the new spot's detail page
    * When creating a spot, the user must add in a preview image, as well as 4 other images to go along side the preview image
    * Upon creating a new spot, there will be no reviews and no rating. Star rating will automatically be set to "new"
  Update: 
    * If a user is logged in, they will be able to only manage the spots they own
    * Upon clicking the "Manage spots" button, the user will be navigated the /spots/current page with the list of spots that they own
    * Each spot has a "Update spot" button
    * When the "Update spot" button is clicked, the user will be navigated to the update form page
    * Once the user made their updates, they can click the "Update Spot" button and it will lead them to the spot page with the new detail 
 for that spot 
  Read: 
    * The landing page will load all spots 
    * Anyone can navigate to that page and check out each spot
    * Each spot tile will show a spot picture, the rating, location, and the price
    * Each spot has a tooltip that shows the spot name when hovered over the spot 
  Delete: 
    * If there is a logged in user and the user owns that spot, they will be able to delete the spot 
    * Each spot has a "Delete" button. 
    * When the user clicks "Delete", the spot will successfully be deleted from the landing page and the manage spots page 

Reviews: 
  Create: 
    * If there is a logged in user and the user does not own that spot, they will be able to create a review for that spot
    * When "Post your review" button is clicked, a modal will pop up and the user will be able to write the review and choose a star rating 
    * Upon submitting the review, the user will be navigated back to the spot detail page with the new review added 
  Delete: 
    * If the review belongs to the logged in user, they will be able to delete the review 
    * A delete button will show underneath the review that belongs to the logged in user
    * The user cannot make two reviews for the same spot 
    * If the delete is successful, the user should not see the review on the spot detail page 
  Read:
    * There will be review(s) for each spot. If there are none, then a heading with "Be the first to write a review" will show
    * Anyone can read reviews regardless if they are logged in or not 
```