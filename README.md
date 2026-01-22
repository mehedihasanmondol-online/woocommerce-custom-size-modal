# WooCommerce Custom Size Selection Modal

A WordPress plugin designed to enhance the user experience by replacing the default WooCommerce "Please select some product options" alert with a professional, custom-designed modal.

## Overview

In standard WooCommerce setups, when a user tries to add a variable product to their cart without selecting an option (like size or color), a default browser alert appears. This plugin intercepts that behavior and displays a sleek, branded modal instead, providing a more integrated feel for your e-commerce store.

## Key Features

- **Custom Modal UI**: Replaces generic browser alerts with a styled modal.
- **Variation Validation**: Automatically checks all required variations before allowing form submission.
- **Smart Interception**: Specifically targets the WooCommerce "Add to Cart" behavior for variable products.
- **Easy Customization**: Centrally managed CSS and JS for quick styling adjustments.
- **Clean Integration**: Uses WordPress hooks for activation, deactivation, and script enqueuing.

## How It Works

### Technical Mechanism
1. **Script Modification**: On activation, the plugin dynamically modifies a specific part of WooCommerce's `add-to-cart-variation.min.js` to disable the default alert logic.
2. **Event Interception**: The custom JavaScript (`js/custom-modal-script.js`) listens for clicks on the `.single_add_to_cart_button`.
3. **Validation**: It verifies if all variations are selected within the product form.
4. **Modal Display**: If validation fails, it prevents the default form submission and triggers the custom modal (`#csm-modal`) with a `fadeIn` effect.

## Installation

1. Download the plugin folder `woocommerce-custom-size-modal`.
2. Upload the folder to your WordPress site's `/wp-content/plugins/` directory.
3. Navigate to **Plugins > Installed Plugins** in your WordPress Admin dashboard.
4. Click **Activate** on the **Custom Size Selection Modal** plugin.

## Project Structure

- `custom-size-modal.php`: The main plugin file containing the modification class and initialization logic.
- `css/custom-modal-style.css`: Contains the layout and design styles for the modal overlay and content.
- `js/custom-modal-script.js`: Handles the jQuery logic for validation and modal triggers.

## Technical Stack

- **PHP**: WordPress Plugin API.
- **JavaScript**: jQuery for DOM manipulation and event handling.
- **CSS**: Vanilla CSS for modern and responsive modal design.

---
*Created by Sabbir*
