o sea el data layer es un esquema de datos:
`
{
  item_id: "ID_UNICO",      // Dinámico
  item_name: "NOMBRE",      // Dinámico
  price: 00.00,             // Dinámico
  item_category: "CATEGORIA" // Dinámico
}
`
y el desarrollador al implementarlo de la siguiente manera:
`
const handleAddToCart = (product) => {
  window.dataLayer.push({
    'event': 'add_to_cart',
    'ecommerce': {
      'items': [{
        'item_id': product.id,        // Aquí entra el valor real
        'item_name': product.name,    // de cualquiera de los 100 productos
        'price': product.price,
        'item_category': product.category
      }]
    }
  });
};
`
Cuando los datos se "empujan" solo caen dentro de la estructura o esquema de datos previamente diseñado por el digital analyst para que este se capture correctamente por GTM y GA4
