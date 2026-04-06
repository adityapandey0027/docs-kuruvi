# 📦 Product Listing API

This API returns all products available in a specific store with support for **pagination, search, filtering, and sorting**.
It is optimized for building modern grocery/e-commerce apps.

---

## 🚀 Endpoint

```
GET /api/products/:storeId/view-products
```

---

## 📌 Description

Fetch all active products available in a given store.
Each product includes:

* Lowest available price (per product)
* Variant details (size, unit)
* Stock availability
* Product metadata (name, brand, description)

---

## 🔧 Query Parameters

| Parameter    | Type    | Required | Description                   |
| ------------ | ------- | -------- | ----------------------------- |
| `page`       | Number  | ❌        | Page number (default: 1)      |
| `limit`      | Number  | ❌        | Items per page (default: 10)  |
| `search`     | String  | ❌        | Search by product name        |
| `categoryId` | String  | ❌        | Filter by category            |
| `sort`       | String  | ❌        | Sorting option                |
| `minPrice`   | Number  | ❌        | Minimum price filter          |
| `maxPrice`   | Number  | ❌        | Maximum price filter          |
| `brand`      | String  | ❌        | Filter by brand               |
| `inStock`    | Boolean | ❌        | Only return products in stock |

---

## 🔄 Sorting Options

| Value        | Description             |
| ------------ | ----------------------- |
| `price_asc`  | Price low → high        |
| `price_desc` | Price high → low        |
| `newest`     | Recently added products |

---

## 📥 Example Requests

### 🔹 Basic Request

```
GET /api/products/:storeId/view-products
```

---

### 🔹 Search + Pagination

```
GET /api/products/:storeId/view-products?search=milk&page=1&limit=10
```

---

### 🔹 Category + Sorting

```
GET /api/products/:storeId/view-products?categoryId=abc123&sort=price_desc
```

---

### 🔹 Full Query Example

```
GET /api/products/:storeId/view-products?search=oil&categoryId=abc123&sort=price_asc&page=2&limit=20&minPrice=50&maxPrice=200&brand=Fortune&inStock=true
```

---

## 📤 Response Format

```json
{
  "success": true,
  "page": 1,
  "limit": 10,
  "count": 10,
  "data": [
    {
      "productId": "69ca67bd2b21a45c554699f8",
      "name": "Fortune oil",
      "brand": "Fortune",
      "description": "Healthy refined oil for daily cooking",
      "categoryId": "65f2a1b2c3d4e5f6a7b8c9d0",
      "price": 99,
      "mrp": 100,
      "size": "bottle",
      "unit": "kg",
      "stock": 10,
      "image": "https://cdn-url/image.jpg"
    }
  ]
}
```

---


## 👨‍💻 Author

Developed as part of a scalable grocery/e-commerce backend system.
