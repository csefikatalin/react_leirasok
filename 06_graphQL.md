# Fecth használata graphQL esetén

## getProducts() – Adatok lekérdezése (query)

A getProducts egy GraphQL query műveletet küld, amely a termékek listáját kéri le a szervertől.

A **query** string: Megnevezi a lekérdezést (GetProducts), meghívja a products mezőt, és felsorolja, pontosan mely mezőket (id, title, price, description, category, image) várja vissza. Nincs benne bemeneti változó.

A **fetch** kérés: Mindig POST metódussal megy a /graphql végpontra, a Content-Type: application/json fejléccel, a body-ban pedig { query } formában küldi el a lekérdezést.

**Kétlépcsős hibavizsgálat**: Először a response.ok ellenőrzi, hogy a HTTP-réteg rendben van-e (pl. nem 404 vagy 500), majd a json.errors?.length nézi meg, hogy a GraphQL-réteg jelzett-e feldolgozási vagy validációs hibát.

**Visszatérési érték**: A sikeres válasz adata a json.data.products útvonalon érkezik meg, és ProductType[] típusként tér vissza.

```javascript
import type { ProductType, ProductWithoutId } from "../types/ProductType";

const GRAPHQL_URL = "http://localhost:8000/graphql";

export async function getProducts(): Promise<ProductType[]> {
  const query = `
    query GetProducts {
      products {
        id
        title
        price
        description
        category
        image
      }
    }
  `;

  const response = await fetch(GRAPHQL_URL, {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      Accept: "application/json",
    },
    body: JSON.stringify({ query }),
  });

  if (!response.ok) {
    throw new Error("Failed to fetch products");
  }

  const json = await response.json();

  if (json.errors?.length) {
    throw new Error(json.errors[0].message);
  }

  return json.data.products;
}
```

## postProduct(product) – Új elem létrehozása (mutation változóval)

A postProduct egy GraphQL mutation műveletet indít, amellyel új terméket hoz létre az adatbázisban, és visszakéri a létrehozott rekord adatait.

A **mutation** és a **változó ($input)**: A mutation CreateProduct($input: ProductInput!) definiálja, hogy a kérés egy **kötelező** (!) ProductInput típusú változót vár, és ezt adja tovább a createProduct(input: $input) mezőnek. A kapcsos zárójelben megadja, milyen mezőket kér vissza az újonnan létrejött termékből.

A **variable**s átadása: A fetch body-jában a query: mutation mellett megjelenik a variables: { input: product } objektum is. Így az adatok biztonságosan, paraméterezve kerülnek a GraphQL változóba (nem string-összefűzéssel).

**Hibakezelés és visszatérés**: Ugyanúgy ellenőrzi a response.ok és a json.errors értékeket, végül a json.data.createProduct objektumot adja vissza (Promise<ProductType>).

```javascript
export async function postProduct(product: ProductWithoutId): Promise<ProductType> {
  const mutation = `
    mutation CreateProduct($input: ProductInput!) {
      createProduct(input: $input) {
        id
        title
        price
        description
        category
        image
      }
    }
  `;

  const response = await fetch(GRAPHQL_URL, {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      Accept: "application/json",
    },
    body: JSON.stringify({
      query: mutation,
      variables: { input: product },
    }),
  });

  if (!response.ok) {
    throw new Error("Failed to create product");
  }

  const json = await response.json();

  if (json.errors?.length) {
    throw new Error(json.errors[0].message);
  }

  return json.data.createProduct;
}
```

## deleteProduct(id) – Elem törlése (mutation azonosítóval)

A deleteProduct egy törlést végző mutation műveletet küld a termék azonosítója (id) alapján.

Az **$id** változó: A mutation DeleteProduct($id: ID!) a GraphQL ID! típusát használja, amely a szerveroldali séma azonosítótípusához illeszkedik; a variables: { id } objektum pedig átadja a függvény paraméterét.

**Visszakért mezők hiánya**: Mivel itt jellemzően csak egy logikai érték (true/false) vagy törlési állapot a válasz, a deleteProduct(id: $id) után nincs külön belső { ... } mezőlista.

**Hibakezelés és visszatérés**: Ha a HTTP-kérés sikertelen vagy a json.errors tömb nem üres, hibát dob; egyébként sikeresen lefut és Promise<void>-dal tér vissza (nem ad vissza külön termékobjektumot).

```javascript
export async function deleteProduct(id: number): Promise<void> {
  const mutation = `
    mutation DeleteProduct($id: ID!) {
      deleteProduct(id: $id)
    }
  `;

  const response = await fetch(GRAPHQL_URL, {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      Accept: "application/json",
    },
    body: JSON.stringify({
      query: mutation,
      variables: { id },
    }),
  });

  if (!response.ok) {
    throw new Error("Nem sikerült törölni a terméket!");
  }

  const json = await response.json();

  if (json.errors?.length) {
    throw new Error(json.errors[0].message);
  }
}
```

