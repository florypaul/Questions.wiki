The useFetch hook can be a reusable custom hook designed to fetch data from an API endpoint. Here's how you can structure it:



       import { useState, useEffect } from 'react';

        const useFetch = (url, dependencies = []) => {
        const [data, setData] = useState(null);
       const [loading, setLoading] = useState(true);
       const [error, setError] = useState(null);

       useEffect(() => {
        const fetchData = async () => {
          setLoading(true);
          try {
            const response = await fetch(url);
            if (!response.ok) {
              throw new Error('Network response was not ok');
            }
            const jsonData = await response.json();
            setData(jsonData);
            setLoading(false);
          } catch (error) {
            setError(error);
            setLoading(false);
          }
        };

        fetchData();
      }, dependencies); // dependencies will trigger re-fetching whenever they change

      return { data, loading, error };
    };

    export default useFetch;



Now, let's use this useFetch hook in both the Product and Product Details pages:


// Product.js

    import React from 'react';
    import useFetch from './useFetch';

    const Product = () => {
      const { data, loading, error } = useFetch('api/products');

      if (loading) return <div>Loading...</div>;
      if (error) return <div>Error: {error.message}</div>;

      return (
        <div>
          {/* Render your product data */}
        </div>
      );
    };

    export default Product;


// ProductDetails.js

    import React from 'react';
    import { useParams } from 'react-router-dom';
    import useFetch from './useFetch';

    const ProductDetails = () => {
      const { id } = useParams();
      const { data, loading, error } = useFetch(`api/products/${id}`, [id]);

      if (loading) return <div>Loading...</div>;
      if (error) return <div>Error: {error.message}</div>;

      return (
        <div>
          {/* Render your product details using data */}
        </div>
      );
    };

    export default ProductDetails;


In the ProductDetails component, we're passing [id] as the dependency array to useFetch. This ensures that whenever the id parameter changes (e.g., when navigating to a different product's details page), the hook will re-fetch the data for that specific product.