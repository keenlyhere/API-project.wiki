## Deja-Moo Store Shape:
```js
store = {
  session: {
    user: {
      id,
      firstName,
      lastName,
      username,
      email
    }
  },
  spots: {
    spots: {
      [spotId]: {
        {
          address,
          avgRating,
          city,
          country,
          createdAt,
          description,
          id,
          lat,
          lng,
          name,
          ownerId,
          previewImage,
          price,
          state,
          updatedAt
        }
      }
    },
    spot: {
       [spotId]: {
        address,
        avgStarRating,
        city,
        country,
        createdAt,
        description,
        id,
        lat,
        lng,
        name,
        numReviews,
        ownerId,
        price,
        state,
        updatedAt,
        SpotImages: [{
          id,
          preview,
          url
        }],
        Owner: {
          firstName,
          id,
          lastName
      },
    },
  },
  reviews: {
    spot: {
      [reviewId]: {
        createdAt,
        id,
        review,
        spotId,
        stars,
        updatedAt,
        userId,
        User: {
          firstName,
          id,
          lastName
        },
        ReviewImages: [{
          id,
          url
        }],
      },
    },
    user: {
      [reviewId]: {
        createdAt,
        id,
        review,
        spotId,
        stars,
        updatedAt,
        userId,
        User: {
          firstName,
          id,
          lastName
        },
        Spot: {
          address,
          city,
          country,
          id,
          lat,
          lng,
          name,
          ownerId,
          previewImage,
          price,
          state,
        },
        ReviewImages: [{
          id,
          url
        }],
      },
    },
  },
  bookings: {
    user: {
      [bookingId]: {
        bookingData,
        Spot: {
          spotData,
        },
      },
    },
    spot: {
      [bookingId]: {
        bookingData,
      },
    },
  },
};
```