import streamlit as st

# --- Page Title ---
st.title("🛒 Mini Amazon Demo")
st.write("A simple Streamlit mock-up showcasing products like an Amazon store.")

# --- Sample Product Data ---
products = [
    {
        "name": "Wireless Headphones",
        "price": 59.99,
        "description": "Bluetooth over-ear headphones with noise cancellation.",
        "image": "https://via.placeholder.com/150"
    },
    {
        "name": "Smart LED Light Bulb",
        "price": 12.49,
        "description": "Color-changing smart bulb compatible with Alexa and Google.",
        "image": "https://via.placeholder.com/150"
    },
    {
        "name": "Portable Power Bank",
        "price": 29.99,
        "description": "10000mAh fast-charging USB-C power bank.",
        "image": "https://via.placeholder.com/150"
    }
]

# --- Sidebar Filters ---
st.sidebar.header("Filter Products")
max_price = st.sidebar.slider("Maximum Price", 0, 100, 100)

filtered = [p for p in products if p["price"] <= max_price]

# --- Display Products ---
for product in filtered:
    st.image(product["image"], width=150)
    st.subheader(f"{product['name']} - ${product['price']}")
    st.write(product["description"])
    if st.button(f"Add to Cart: {product['name']}"):
        st.success(f"Added '{product['name']}' to cart!")
    st.divider()

# --- Footer ---
st.info("This is a simple demo and not connected to Amazon.")
