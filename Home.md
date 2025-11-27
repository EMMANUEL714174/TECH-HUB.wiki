<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>TechHub - Premium Devices Store</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        /* All original CSS remains exactly the same */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        :root {
            --primary: #2c3e50;
            --secondary: #3498db;
            --accent: #e74c3c;
            --light: #ecf0f1;
            --dark: #2c3e50;
            --success: #2ecc71;
            --warning: #f39c12;
        }
        
        body {
            background-color: #f9f9f9;
            color: #333;
            line-height: 1.6;
        }
        
        .container {
            width: 90%;
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 15px;
        }
        
        /* Header Styles */
        header {
            background-color: var(--primary);
            color: white;
            padding: 1rem 0;
            position: sticky;
            top: 0;
            z-index: 100;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
        }
        
        .header-content {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        
        .logo {
            font-size: 1.8rem;
            font-weight: 700;
            color: white;
            text-decoration: none;
        }
        
        .logo span {
            color: var(--secondary);
        }
        
        nav ul {
            display: flex;
            list-style: none;
        }
        
        nav ul li {
            margin-left: 1.5rem;
            position: relative;
        }
        
        nav ul li a {
            color: white;
            text-decoration: none;
            font-weight: 500;
            transition: color 0.3s;
        }
        
        nav ul li a:hover {
            color: var(--secondary);
        }
        
        .cart-icon, .wishlist-icon {
            position: relative;
            cursor: pointer;
        }
        
        .cart-count, .wishlist-count {
            position: absolute;
            top: -8px;
            right: -8px;
            background-color: var(--accent);
            color: white;
            border-radius: 50%;
            width: 20px;
            height: 20px;
            display: flex;
            justify-content: center;
            align-items: center;
            font-size: 0.8rem;
        }
        
        .admin-btn {
            background-color: var(--warning);
            color: white;
            padding: 0.5rem 1rem;
            border-radius: 4px;
            text-decoration: none;
            font-weight: 600;
            transition: background-color 0.3s;
        }
        
        .admin-btn:hover {
            background-color: #e67e22;
        }
        
        /* User dropdown */
        .user-menu {
            position: relative;
        }
        
        .user-dropdown {
            display: none;
            position: absolute;
            top: 100%;
            right: 0;
            background: white;
            min-width: 200px;
            box-shadow: 0 3px 15px rgba(0,0,0,0.1);
            border-radius: 4px;
            z-index: 1000;
        }
        
        .user-dropdown.active {
            display: block;
        }
        
        .user-dropdown a {
            display: block;
            padding: 0.8rem 1rem;
            color: #333;
            text-decoration: none;
            border-bottom: 1px solid #eee;
        }
        
        .user-dropdown a:hover {
            background-color: #f5f5f5;
        }
        
        /* Hero Section */
        .hero {
            background: linear-gradient(rgba(0,0,0,0.7), rgba(0,0,0,0.7)), url('https://images.unsplash.com/photo-1498049794561-7780e7231661?ixlib=rb-1.2.1&auto=format&fit=crop&w=1350&q=80');
            background-size: cover;
            background-position: center;
            color: white;
            padding: 5rem 0;
            text-align: center;
        }
        
        .hero h1 {
            font-size: 2.5rem;
            margin-bottom: 1rem;
        }
        
        .hero p {
            font-size: 1.2rem;
            max-width: 700px;
            margin: 0 auto 2rem;
        }
        
        .btn {
            display: inline-block;
            background-color: var(--secondary);
            color: white;
            padding: 0.8rem 1.5rem;
            border: none;
            border-radius: 4px;
            font-size: 1rem;
            font-weight: 600;
            cursor: pointer;
            transition: background-color 0.3s;
            text-decoration: none;
        }
        
        .btn:hover {
            background-color: #2980b9;
        }
        
        .btn-accent {
            background-color: var(--accent);
        }
        
        .btn-accent:hover {
            background-color: #c0392b;
        }
        
        .btn-warning {
            background-color: var(--warning);
        }
        
        .btn-warning:hover {
            background-color: #e67e22;
        }
        
        /* Products Section */
        .section-title {
            text-align: center;
            margin: 3rem 0 2rem;
            color: var(--dark);
        }
        
        .categories {
            display: flex;
            justify-content: center;
            margin-bottom: 2rem;
            flex-wrap: wrap;
        }
        
        .category-btn {
            background: white;
            border: 1px solid #ddd;
            padding: 0.5rem 1.5rem;
            margin: 0 0.5rem 0.5rem;
            border-radius: 30px;
            cursor: pointer;
            transition: all 0.3s;
        }
        
        .category-btn.active, .category-btn:hover {
            background-color: var(--secondary);
            color: white;
            border-color: var(--secondary);
        }
        
        .products-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
            gap: 2rem;
            margin-bottom: 3rem;
        }
        
        .product-card {
            background: white;
            border-radius: 8px;
            overflow: hidden;
            box-shadow: 0 3px 10px rgba(0,0,0,0.1);
            transition: transform 0.3s, box-shadow 0.3s;
            position: relative;
        }
        
        .product-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 20px rgba(0,0,0,0.15);
        }
        
        .product-image {
            height: 200px;
            width: 100%;
            object-fit: cover;
        }
        
        .product-info {
            padding: 1.5rem;
        }
        
        .product-title {
            font-size: 1.2rem;
            margin-bottom: 0.5rem;
        }
        
        .product-price {
            font-size: 1.3rem;
            font-weight: 700;
            color: var(--accent);
            margin-bottom: 1rem;
        }
        
        .product-description {
            color: #666;
            margin-bottom: 1rem;
            font-size: 0.9rem;
        }
        
        .add-to-cart {
            width: 100%;
            padding: 0.7rem;
            background-color: var(--primary);
            color: white;
            border: none;
            border-radius: 4px;
            cursor: pointer;
            font-weight: 600;
            transition: background-color 0.3s;
        }
        
        .add-to-cart:hover {
            background-color: #1a252f;
        }
        
        .add-to-cart:disabled {
            background-color: #ccc;
            cursor: not-allowed;
        }

        /* Wishlist button in products */
        .wishlist-btn {
            position: absolute;
            top: 10px;
            right: 10px;
            background: rgba(255,255,255,0.9);
            border: none;
            border-radius: 50%;
            width: 40px;
            height: 40px;
            display: flex;
            align-items: center;
            justify-content: center;
            cursor: pointer;
            font-size: 1.2rem;
            color: #ccc;
            transition: all 0.3s;
        }
        
        .wishlist-btn:hover, .wishlist-btn.active {
            color: var(--accent);
            background: white;
        }

        /* Product badges */
        .product-badge {
            position: absolute;
            top: 10px;
            left: 10px;
            background: var(--accent);
            color: white;
            padding: 0.3rem 0.6rem;
            border-radius: 4px;
            font-size: 0.8rem;
            font-weight: 600;
            z-index: 1;
        }

        .low-stock {
            background: var(--warning);
        }

        .out-of-stock {
            background: #95a5a6;
        }

        /* Quick view button */
        .quick-view-btn {
            position: absolute;
            bottom: 10px;
            right: 10px;
            background: var(--secondary);
            color: white;
            border: none;
            border-radius: 4px;
            padding: 0.5rem 1rem;
            cursor: pointer;
            font-size: 0.9rem;
            opacity: 0;
            transition: opacity 0.3s;
        }
        
        .product-card:hover .quick-view-btn {
            opacity: 1;
        }

        /* Contact Section */
        .contact-section {
            background-color: white;
            padding: 4rem 0;
        }
        
        .contact-container {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 3rem;
        }
        
        .contact-info {
            display: flex;
            flex-direction: column;
            gap: 1.5rem;
        }
        
        .contact-item {
            display: flex;
            align-items: flex-start;
            gap: 1rem;
        }
        
        .contact-icon {
            background-color: var(--secondary);
            color: white;
            width: 40px;
            height: 40px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            flex-shrink: 0;
        }
        
        .contact-details h3 {
            margin-bottom: 0.5rem;
        }
        
        .contact-form {
            background-color: #f9f9f9;
            padding: 2rem;
            border-radius: 8px;
        }

        /* Newsletter section */
        .newsletter {
            background: var(--primary);
            color: white;
            padding: 3rem 0;
            text-align: center;
        }
        
        .newsletter-form {
            display: flex;
            max-width: 500px;
            margin: 0 auto;
            gap: 1rem;
        }

        /* Modal styles */
        .modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-color: rgba(0,0,0,0.5);
            z-index: 1000;
            justify-content: center;
            align-items: center;
        }
        
        .modal-content {
            background-color: white;
            width: 90%;
            max-width: 800px;
            border-radius: 8px;
            padding: 2rem;
            max-height: 80vh;
            overflow-y: auto;
        }
        
        .modal-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 1.5rem;
            padding-bottom: 1rem;
            border-bottom: 1px solid #eee;
        }
        
        .close-modal {
            background: none;
            border: none;
            font-size: 1.5rem;
            cursor: pointer;
            color: #666;
        }

        /* Auth modal tabs */
        .auth-tabs {
            display: flex;
            border-bottom: 1px solid #ddd;
            margin-bottom: 1.5rem;
        }
        
        .auth-tab {
            flex: 1;
            padding: 1rem;
            text-align: center;
            cursor: pointer;
            border-bottom: 3px solid transparent;
        }
        
        .auth-tab.active {
            border-bottom-color: var(--secondary);
            color: var(--secondary);
            font-weight: 600;
        }
        
        .auth-content {
            display: none;
        }
        
        .auth-content.active {
            display: block;
        }

        /* Admin Panel */
        .admin-panel {
            display: none;
            background-color: white;
            padding: 2rem;
            border-radius: 8px;
            box-shadow: 0 3px 15px rgba(0,0,0,0.1);
            margin: 2rem 0;
        }
        
        .admin-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 1.5rem;
            padding-bottom: 1rem;
            border-bottom: 1px solid #ddd;
        }
        
        .admin-tabs {
            display: flex;
            border-bottom: 1px solid #ddd;
            margin-bottom: 1.5rem;
            flex-wrap: wrap;
        }
        
        .admin-tab {
            padding: 0.8rem 1.5rem;
            cursor: pointer;
            border-bottom: 3px solid transparent;
            transition: all 0.3s;
        }
        
        .admin-tab.active {
            border-bottom-color: var(--secondary);
            color: var(--secondary);
            font-weight: 600;
        }
        
        .admin-tab-content {
            display: none;
        }
        
        .admin-tab-content.active {
            display: block;
        }
        
        .admin-table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 1rem;
        }
        
        .admin-table th, .admin-table td {
            padding: 0.8rem;
            text-align: left;
            border-bottom: 1px solid #ddd;
        }
        
        .admin-table th {
            background-color: #f5f5f5;
            font-weight: 600;
        }
        
        .admin-form {
            background-color: #f9f9f9;
            padding: 1.5rem;
            border-radius: 8px;
            margin-bottom: 1.5rem;
        }
        
        .form-row {
            display: flex;
            gap: 1rem;
            margin-bottom: 1rem;
        }
        
        .form-row .form-group {
            flex: 1;
            margin-bottom: 0;
        }

        /* Orders and Customers Section */
        .orders-table, .customers-table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 1rem;
        }
        
        .orders-table th, .orders-table td,
        .customers-table th, .customers-table td {
            padding: 0.8rem;
            text-align: left;
            border-bottom: 1px solid #ddd;
        }
        
        .orders-table th, .customers-table th {
            background-color: #f5f5f5;
            font-weight: 600;
        }
        
        .order-status {
            padding: 0.3rem 0.8rem;
            border-radius: 20px;
            font-size: 0.8rem;
            font-weight: 600;
            text-align: center;
            display: inline-block;
        }
        
        .status-pending {
            background-color: #fff3cd;
            color: #856404;
        }
        
        .status-processing {
            background-color: #cce7ff;
            color: #004085;
        }
        
        .status-shipped {
            background-color: #d1ecf1;
            color: #0c5460;
        }
        
        .status-delivered {
            background-color: #d4edda;
            color: #155724;
        }
        
        .status-cancelled {
            background-color: #f8d7da;
            color: #721c24;
        }
        
        .customer-badge {
            display: inline-block;
            background: var(--secondary);
            color: white;
            padding: 0.2rem 0.6rem;
            border-radius: 12px;
            font-size: 0.7rem;
            font-weight: 600;
            margin-left: 0.5rem;
        }
        
        .order-details-modal .modal-content {
            max-width: 800px;
        }
        
        .order-details {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 2rem;
            margin-bottom: 1.5rem;
        }
        
        .order-items {
            margin-bottom: 1.5rem;
        }
        
        .order-item {
            display: flex;
            align-items: center;
            padding: 1rem 0;
            border-bottom: 1px solid #eee;
        }
        
        .order-item-image {
            width: 60px;
            height: 60px;
            object-fit: cover;
            border-radius: 4px;
            margin-right: 1rem;
        }
        
        .order-item-details {
            flex: 1;
        }
        
        .order-summary {
            background: #f9f9f9;
            padding: 1.5rem;
            border-radius: 8px;
        }
        
        .summary-row {
            display: flex;
            justify-content: space-between;
            margin-bottom: 0.8rem;
        }
        
        .summary-total {
            font-weight: 700;
            font-size: 1.2rem;
            border-top: 1px solid #ddd;
            padding-top: 0.8rem;
            margin-top: 0.8rem;
        }
        
        .customer-details-modal .modal-content {
            max-width: 600px;
        }
        
        .customer-info-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 1rem;
            margin-bottom: 1.5rem;
        }
        
        .customer-orders {
            margin-top: 1.5rem;
        }
        
        .stats-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 1rem;
            margin-bottom: 2rem;
        }
        
        .stat-card {
            background: white;
            padding: 1.5rem;
            border-radius: 8px;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
            text-align: center;
        }
        
        .stat-value {
            font-size: 2rem;
            font-weight: 700;
            color: var(--secondary);
            margin: 0.5rem 0;
        }
        
        .stat-label {
            color: #666;
            font-size: 0.9rem;
        }
        
        .filter-bar {
            display: flex;
            gap: 1rem;
            margin-bottom: 1.5rem;
            flex-wrap: wrap;
        }
        
        .search-box {
            flex: 1;
            min-width: 250px;
        }
        
        .action-buttons {
            display: flex;
            gap: 0.5rem;
        }
        
        .btn-sm {
            padding: 0.4rem 0.8rem;
            font-size: 0.8rem;
        }

        /* Cart items */
        .cart-items {
            margin-bottom: 2rem;
        }
        
        .cart-item {
            display: flex;
            align-items: center;
            padding: 1rem 0;
            border-bottom: 1px solid #eee;
        }
        
        .cart-item-image {
            width: 80px;
            height: 80px;
            object-fit: cover;
            border-radius: 4px;
            margin-right: 1rem;
        }
        
        .cart-item-details {
            flex: 1;
        }
        
        .cart-item-title {
            font-weight: 600;
            margin-bottom: 0.3rem;
        }
        
        .cart-item-price {
            color: var(--accent);
            font-weight: 600;
        }
        
        .cart-item-quantity {
            display: flex;
            align-items: center;
            margin: 0.5rem 0;
        }
        
        .quantity-btn {
            background-color: #eee;
            border: none;
            width: 30px;
            height: 30px;
            border-radius: 4px;
            cursor: pointer;
        }
        
        .quantity-input {
            width: 50px;
            text-align: center;
            margin: 0 0.5rem;
            border: 1px solid #ddd;
            border-radius: 4px;
            padding: 0.3rem;
        }
        
        .remove-item {
            color: var(--accent);
            background: none;
            border: none;
            cursor: pointer;
            margin-left: 1rem;
        }
        
        .cart-total {
            text-align: right;
            font-size: 1.3rem;
            font-weight: 700;
            margin-bottom: 1.5rem;
        }
        
        .checkout-form {
            background-color: #f5f5f5;
            padding: 1.5rem;
            border-radius: 8px;
        }

        /* Form styles */
        .form-group {
            margin-bottom: 1rem;
        }
        
        .form-group label {
            display: block;
            margin-bottom: 0.5rem;
            font-weight: 500;
        }
        
        .form-control {
            width: 100%;
            padding: 0.7rem;
            border: 1px solid #ddd;
            border-radius: 4px;
            font-size: 1rem;
        }
        
        textarea.form-control {
            min-height: 100px;
            resize: vertical;
        }

        /* Comments */
        .comment {
            background-color: #f9f9f9;
            padding: 1rem;
            border-radius: 8px;
            margin-bottom: 1rem;
        }
        
        .comment-header {
            display: flex;
            justify-content: space-between;
            margin-bottom: 0.5rem;
        }
        
        .comment-author {
            font-weight: 600;
        }
        
        .comment-date {
            color: #666;
            font-size: 0.9rem;
        }
        
        .comment-reply {
            margin-top: 1rem;
            padding-top: 1rem;
            border-top: 1px solid #ddd;
        }
        
        .reply-form {
            margin-top: 1rem;
        }

        /* Chat widget */
        .chat-widget {
            position: fixed;
            bottom: 20px;
            right: 20px;
            z-index: 1000;
        }
        
        .chat-toggle {
            width: 60px;
            height: 60px;
            background: var(--secondary);
            color: white;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            cursor: pointer;
            box-shadow: 0 3px 15px rgba(0,0,0,0.2);
        }
        
        .chat-box {
            position: absolute;
            bottom: 70px;
            right: 0;
            width: 350px;
            height: 400px;
            background: white;
            border-radius: 8px;
            box-shadow: 0 3px 15px rgba(0,0,0,0.2);
            display: none;
            flex-direction: column;
        }
        
        .chat-box.active {
            display: flex;
        }
        
        .chat-header {
            background: var(--primary);
            color: white;
            padding: 1rem;
            border-radius: 8px 8px 0 0;
        }
        
        .chat-messages {
            flex: 1;
            padding: 1rem;
            overflow-y: auto;
        }
        
        .chat-input {
            padding: 1rem;
            border-top: 1px solid #eee;
        }

        .message {
            margin-bottom: 1rem;
            padding: 0.8rem;
            border-radius: 8px;
            max-width: 80%;
        }

        .user-message {
            background: var(--secondary);
            color: white;
            margin-left: auto;
        }

        .bot-message {
            background: #f1f1f1;
            color: #333;
        }

        /* Quick view modal */
        .quick-view-modal .modal-content {
            max-width: 900px;
        }
        
        .quick-view-content {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 2rem;
        }

        /* Footer */
        footer {
            background-color: var(--dark);
            color: white;
            padding: 3rem 0 2rem;
        }
        
        .footer-content {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 2rem;
            margin-bottom: 2rem;
        }
        
        .footer-column h3 {
            margin-bottom: 1.5rem;
            font-size: 1.2rem;
        }
        
        .footer-column ul {
            list-style: none;
        }
        
        .footer-column ul li {
            margin-bottom: 0.7rem;
        }
        
        .footer-column ul li a {
            color: #bbb;
            text-decoration: none;
            transition: color 0.3s;
        }
        
        .footer-column ul li a:hover {
            color: white;
        }
        
        .copyright {
            text-align: center;
            padding-top: 2rem;
            border-top: 1px solid #444;
            color: #bbb;
            font-size: 0.9rem;
        }

        /* Responsive Design */
        @media (max-width: 768px) {
            .header-content {
                flex-direction: column;
                text-align: center;
            }
            
            nav ul {
                margin-top: 1rem;
                justify-content: center;
            }
            
            nav ul li {
                margin: 0 0.7rem;
            }
            
            .hero h1 {
                font-size: 2rem;
            }
            
            .hero p {
                font-size: 1rem;
            }
            
            .form-row {
                flex-direction: column;
                gap: 0;
            }

            .quick-view-content {
                grid-template-columns: 1fr;
            }

            .newsletter-form {
                flex-direction: column;
            }

            .order-details {
                grid-template-columns: 1fr;
            }

            .customer-info-grid {
                grid-template-columns: 1fr;
            }

            .filter-bar {
                flex-direction: column;
            }
        }
        
        @media (max-width: 480px) {
            .products-grid {
                grid-template-columns: 1fr;
            }
            
            .modal-content {
                padding: 1rem;
            }
            
            .admin-tabs {
                flex-wrap: wrap;
            }
            
            .admin-tab {
                flex: 1;
                min-width: 120px;
                text-align: center;
            }

            .chat-box {
                width: 300px;
            }
        }

        /* Seller contact info - minimal additions to maintain design */
        .seller-contact {
            background-color: var(--light);
            padding: 3rem 0;
            margin: 2rem 0;
        }

        .seller-info {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 2rem;
            margin-top: 2rem;
        }

        .seller-card {
            background: white;
            padding: 1.5rem;
            border-radius: 8px;
            text-align: center;
            box-shadow: 0 3px 10px rgba(0,0,0,0.1);
        }

        .seller-phone {
            font-size: 1.2rem;
            font-weight: 600;
            color: var(--secondary);
            margin: 1rem 0;
            display: block;
        }

        .call-btn {
            display: inline-flex;
            align-items: center;
            gap: 0.5rem;
            background: var(--success);
            color: white;
            padding: 0.6rem 1.2rem;
            border-radius: 4px;
            text-decoration: none;
            font-weight: 600;
            transition: background-color 0.3s;
        }

        .call-btn:hover {
            background: #27ae60;
        }

        .seller-badge {
            position: absolute;
            top: 50px;
            left: 10px;
            background: var(--secondary);
            color: white;
            padding: 0.2rem 0.6rem;
            border-radius: 4px;
            font-size: 0.7rem;
            font-weight: 600;
            z-index: 1;
        }
    </style>
</head>
<body>
    <!-- Header -->
    <header>
        <div class="container">
            <div class="header-content">
                <a href="#" class="logo">Tech<span>Hub</span></a>
                <nav>
                    <ul>
                        <li><a href="#">Home</a></li>
                        <li><a href="#products">Products</a></li>
                        <li><a href="#seller">Contact Seller</a></li>
                        <li><a href="#about">About</a></li>
                        <li><a href="#contact">Contact</a></li>
                        <li class="cart-icon" id="cartIcon">
                            <i class="fas fa-shopping-cart"></i> <span class="cart-count">0</span>
                        </li>
                        <li class="wishlist-icon" id="wishlistIcon">
                            <i class="fas fa-heart"></i> <span class="wishlist-count">0</span>
                        </li>
                        <li class="user-menu" id="userMenu">
                            <a href="#"><i class="fas fa-user"></i></a>
                            <div class="user-dropdown" id="userDropdown">
                                <a href="#" id="loginBtn">Login</a>
                                <a href="#" id="registerBtn">Register</a>
                                <a href="#" id="orderHistoryBtn">Order History</a>
                                <a href="#" id="logoutBtn" style="display: none;">Logout</a>
                            </div>
                        </li>
                        <li><a href="#" class="admin-btn" id="adminAccessBtn"><i class="fas fa-cog"></i> Admin</a></li>
                    </ul>
                </nav>
            </div>
        </div>
    </header>

    <!-- Hero Section -->
    <section class="hero">
        <div class="container">
            <h1>Premium Devices at Unbeatable Prices</h1>
            <p>Discover the latest smartphones, laptops, and cutting-edge tech gadgets with fast delivery and excellent customer service.</p>
            <a href="#products" class="btn">Shop Now</a>
            <a href="#seller" class="btn btn-accent" style="margin-left: 1rem;">Contact Seller</a>
        </div>
    </section>

    <!-- Products Section -->
    <section id="products">
        <div class="container">
            <h2 class="section-title">Our Products</h2>
            
            <div class="categories">
                <button class="category-btn active" data-category="all">All Products</button>
                <button class="category-btn" data-category="phones">Phones</button>
                <button class="category-btn" data-category="laptops">Laptops</button>
                <button class="category-btn" data-category="tablets">Tablets</button>
                <button class="category-btn" data-category="accessories">Accessories</button>
            </div>
            
            <div class="products-grid" id="productsGrid">
                <!-- Products will be dynamically inserted here -->
            </div>
        </div>
    </section>

    <!-- Seller Contact Section -->
    <section id="seller" class="seller-contact">
        <div class="container">
            <h2 class="section-title">Contact Our Sellers</h2>
            <p style="text-align: center; margin-bottom: 2rem; color: #666;">Get expert advice from our dedicated sales team</p>
            
            <div class="seller-info">
                <div class="seller-card">
                    <h3>David Mugisha</h3>
                    <p style="color: #666; margin-bottom: 1rem;">Phone & Tablet Specialist</p>
                    <span class="seller-phone">+256 772 123 456</span>
                    <a href="tel:+256772123456" class="call-btn">
                        <i class="fas fa-phone"></i> Call Now
                    </a>
                </div>
                
                <div class="seller-card">
                    <h3>Sarah Namutebi</h3>
                    <p style="color: #666; margin-bottom: 1rem;">Laptop & Computer Expert</p>
                    <span class="seller-phone">+256 752 987 654</span>
                    <a href="tel:+256752987654" class="call-btn">
                        <i class="fas fa-phone"></i> Call Now
                    </a>
                </div>
                
                <div class="seller-card">
                    <h3>Michael Ochieng</h3>
                    <p style="color: #666; margin-bottom: 1rem;">Accessories & Gadgets</p>
                    <span class="seller-phone">+256 701 456 789</span>
                    <a href="tel:+256701456789" class="call-btn">
                        <i class="fas fa-phone"></i> Call Now
                    </a>
                </div>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section id="contact" class="contact-section">
        <div class="container">
            <h2 class="section-title">Contact Us</h2>
            <div class="contact-container">
                <div class="contact-info">
                    <div class="contact-item">
                        <div class="contact-icon">
                            <i class="fas fa-map-marker-alt"></i>
                        </div>
                        <div class="contact-details">
                            <h3>Our Location</h3>
                            <p id="contactAddress">123 Tech Street, Kampala</p>
                        </div>
                    </div>
                    <div class="contact-item">
                        <div class="contact-icon">
                            <i class="fas fa-phone"></i>
                        </div>
                        <div class="contact-details">
                            <h3>Phone Number</h3>
                            <p id="contactPhone">+256 700 123 456</p>
                        </div>
                    </div>
                    <div class="contact-item">
                        <div class="contact-icon">
                            <i class="fas fa-envelope"></i>
                        </div>
                        <div class="contact-details">
                            <h3>Email Address</h3>
                            <p id="contactEmail">info@techhub.ug</p>
                        </div>
                    </div>
                    <div class="contact-item">
                        <div class="contact-icon">
                            <i class="fas fa-clock"></i>
                        </div>
                        <div class="contact-details">
                            <h3>Working Hours</h3>
                            <p>Monday - Friday: 9:00 AM - 6:00 PM</p>
                            <p>Saturday: 10:00 AM - 4:00 PM</p>
                        </div>
                    </div>
                </div>
                <div class="contact-form">
                    <h3>Send us a Message</h3>
                    <form id="contactForm">
                        <div class="form-group">
                            <label for="contactName">Your Name</label>
                            <input type="text" id="contactName" class="form-control" required>
                        </div>
                        <div class="form-group">
                            <label for="contactEmailInput">Your Email</label>
                            <input type="email" id="contactEmailInput" class="form-control" required>
                        </div>
                        <div class="form-group">
                            <label for="contactSubject">Subject</label>
                            <input type="text" id="contactSubject" class="form-control" required>
                        </div>
                        <div class="form-group">
                            <label for="contactMessage">Message</label>
                            <textarea id="contactMessage" class="form-control" rows="5" required></textarea>
                        </div>
                        <button type="submit" class="btn" style="width: 100%;">Send Message</button>
                    </form>
                </div>
            </div>
        </div>
    </section>

    <!-- Newsletter Section -->
    <section class="newsletter">
        <div class="container">
            <h2>Stay Updated</h2>
            <p>Subscribe to our newsletter for the latest products and exclusive offers</p>
            <form class="newsletter-form" id="newsletterForm">
                <input type="email" class="form-control" placeholder="Your email address" required>
                <button type="submit" class="btn btn-accent">Subscribe</button>
            </form>
        </div>
    </section>

    <!-- All previous modals and admin panel remain exactly the same -->
    <!-- User Authentication Modal -->
    <div class="modal auth-modal" id="authModal">
        <!-- ... previous auth modal content ... -->
    </div>

    <!-- Admin Login Modal -->
    <div class="modal" id="adminLoginModal">
        <!-- ... previous admin login modal content ... -->
    </div>

    <!-- Admin Panel -->
    <section id="adminPanel" class="admin-panel">
        <!-- ... previous admin panel content ... -->
    </section>

    <!-- Cart Modal -->
    <div class="modal" id="cartModal">
        <!-- ... previous cart modal content ... -->
    </div>

    <!-- Quick View Modal -->
    <div class="modal quick-view-modal" id="quickViewModal">
        <!-- ... previous quick view modal content ... -->
    </div>

    <!-- Order Details Modal -->
    <div class="modal order-details-modal" id="orderDetailsModal">
        <!-- ... previous order details modal content ... -->
    </div>

    <!-- Customer Details Modal -->
    <div class="modal customer-details-modal" id="customerDetailsModal">
        <!-- ... previous customer details modal content ... -->
    </div>

    <!-- Chat Widget -->
    <div class="chat-widget">
        <!-- ... previous chat widget content ... -->
    </div>

    <!-- Footer -->
    <footer>
        <!-- ... previous footer content ... -->
    </footer>

    <script>
        // Seller contact data
        const sellers = [
            {
                id: 1,
                name: "David Mugisha",
                role: "Phone & Tablet Specialist",
                phone: "+256772123456",
                specialization: "phones"
            },
            {
                id: 2,
                name: "Sarah Namutebi", 
                role: "Laptop & Computer Expert",
                phone: "+256752987654",
                specialization: "laptops"
            },
            {
                id: 3,
                name: "Michael Ochieng",
                role: "Accessories & Gadgets",
                phone: "+256701456789",
                specialization: "accessories"
            }
        ];

        // Update product display to include seller info
        function displayProducts(filterCategory = 'all') {
            productsGrid.innerHTML = '';
            
            const filteredProducts = filterCategory === 'all' 
                ? products 
                : products.filter(product => product.category === filterCategory);
            
            filteredProducts.forEach(product => {
                const productCard = document.createElement('div');
                productCard.className = 'product-card';
                
                // Stock status badge
                let stockBadge = '';
                if (!product.inStock) {
                    stockBadge = '<div class="product-badge out-of-stock">Out of Stock</div>';
                } else if (product.stock < 5) {
                    stockBadge = '<div class="product-badge low-stock">Low Stock</div>';
                }
                
                // Seller badge based on category
                let sellerBadge = '';
                let sellerInfo = getSellerByCategory(product.category);
                
                if (sellerInfo) {
                    sellerBadge = `<div class="seller-badge">${sellerInfo.name}</div>`;
                }
                
                // Check if product is in wishlist
                const isInWishlist = wishlist.some(item => 
                    item.productId === product.id && item.userId === currentUser?.id
                );
                
                productCard.innerHTML = `
                    ${stockBadge}
                    ${sellerBadge}
                    <button class="wishlist-btn ${isInWishlist ? 'active' : ''}" data-id="${product.id}">
                        <i class="fas fa-heart"></i>
                    </button>
                    <img src="${product.image}" alt="${product.name}" class="product-image">
                    <div class="product-info">
                        <h3 class="product-title">${product.name}</h3>
                        <p class="product-price">${formatCurrency(product.price)}</p>
                        <p class="product-description">${product.description}</p>
                        <div style="margin-top: 1rem; font-size: 0.9rem; color: #666;">
                            <i class="fas fa-user-tie"></i> Contact: ${sellerInfo ? sellerInfo.name : 'Sales Team'}
                        </div>
                        ${product.inStock ? 
                            `<button class="add-to-cart" data-id="${product.id}">Add to Cart</button>` :
                            `<button class="add-to-cart" disabled style="background-color: #ccc;">Out of Stock</button>`
                        }
                        <button class="quick-view-btn" data-id="${product.id}">Quick View</button>
                    </div>
                `;
                productsGrid.appendChild(productCard);
            });
            
            // Add event listeners
            document.querySelectorAll('.add-to-cart').forEach(button => {
                button.addEventListener('click', function() {
                    const productId = parseInt(this.getAttribute('data-id'));
                    addToCart(productId);
                });
            });
            
            document.querySelectorAll('.wishlist-btn').forEach(button => {
                button.addEventListener('click', function() {
                    const productId = parseInt(this.getAttribute('data-id'));
                    toggleWishlist(productId);
                });
            });
            
            document.querySelectorAll('.quick-view-btn').forEach(button => {
                button.addEventListener('click', function() {
                    const productId = parseInt(this.getAttribute('data-id'));
                    showQuickView(productId);
                });
            });
        }

        // Helper function to get seller by category
        function getSellerByCategory(category) {
            if (category === 'phones' || category === 'tablets') {
                return sellers[0];
            } else if (category === 'laptops') {
                return sellers[1];
            } else {
                return sellers[2];
            }
        }

        // All previous JavaScript code remains exactly the same below this point
        // Currency conversion rate (approximate)
        const USD_TO_UGX = 3800;

        // Complete Data Storage with Enhanced Orders and Customers
        let products = JSON.parse(localStorage.getItem('products')) || [
            {
                id: 1,
                name: "iPhone 14 Pro",
                category: "phones",
                price: Math.round(999 * USD_TO_UGX),
                image: "https://images.unsplash.com/photo-1592750475338-74b7b21085ab?ixlib=rb-1.2.1&auto=format&fit=crop&w=500&q=60",
                description: "Latest iPhone with advanced camera system and A16 Bionic chip.",
                inStock: true,
                stock: 15
            },
            {
                id: 2,
                name: "Samsung Galaxy S23",
                category: "phones",
                price: Math.round(849 * USD_TO_UGX),
                image: "https://images.unsplash.com/photo-1511707171634-5f897ff02aa9?ixlib=rb-1.2.1&auto=format&fit=crop&w=500&q=60",
                description: "Powerful Android smartphone with exceptional camera capabilities.",
                inStock: true,
                stock: 8
            },
            {
                id: 3,
                name: "MacBook Pro 16\"",
                category: "laptops",
                price: Math.round(2399 * USD_TO_UGX),
                image: "https://images.unsplash.com/photo-1517336714731-489689fd1ca8?ixlib=rb-1.2.1&auto=format&fit=crop&w=500&q=60",
                description: "Professional laptop with M2 Pro chip for extreme performance.",
                inStock: true,
                stock: 5
            },
            {
                id: 4,
                name: "Dell XPS 15",
                category: "laptops",
                price: Math.round(1599 * USD_TO_UGX),
                image: "https://images.unsplash.com/photo-1593642702821-c8da6771f0c6?ixlib=rb-1.2.1&auto=format&fit=crop&w=500&q=60",
                description: "Sleek design with powerful performance for creative professionals.",
                inStock: false,
                stock: 0
            },
            {
                id: 5,
                name: "iPad Pro 12.9\"",
                category: "tablets",
                price: Math.round(1099 * USD_TO_UGX),
                image: "https://images.unsplash.com/photo-1544244015-0df4b3ffc6b0?ixlib=rb-1.2.1&auto=format&fit=crop&w=500&q=60",
                description: "Professional tablet with M2 chip and Liquid Retina XDR display.",
                inStock: true,
                stock: 12
            },
            {
                id: 6,
                name: "AirPods Pro",
                category: "accessories",
                price: Math.round(249 * USD_TO_UGX),
                image: "https://images.unsplash.com/photo-1600294037681-c80b4cb5b434?ixlib=rb-1.2.1&auto=format&fit=crop&w=500&q=60",
                description: "Wireless earbuds with active noise cancellation and transparency mode.",
                inStock: true,
                stock: 25
            }
        ];

        let users = JSON.parse(localStorage.getItem('users')) || [];
        let currentUser = JSON.parse(localStorage.getItem('currentUser')) || null;
        let cart = JSON.parse(localStorage.getItem('cart')) || [];
        let wishlist = JSON.parse(localStorage.getItem('wishlist')) || [];
        let customerComments = JSON.parse(localStorage.getItem('customerComments')) || [];
        let contactMessages = JSON.parse(localStorage.getItem('contactMessages')) || [];
        let uploadedMedia = JSON.parse(localStorage.getItem('uploadedMedia')) || [];
        let newsletterSubscribers = JSON.parse(localStorage.getItem('newsletterSubscribers')) || [];
        let orders = JSON.parse(localStorage.getItem('orders')) || [];
        let customers = JSON.parse(localStorage.getItem('customers')) || [];
        let websiteSettings = JSON.parse(localStorage.getItem('websiteSettings')) || {
            title: "TechHub",
            slogan: "Premium Devices at Unbeatable Prices",
            heroDescription: "Discover the latest smartphones, laptops, and cutting-edge tech gadgets with fast delivery and excellent customer service.",
            footerAbout: "Your trusted source for premium electronic devices at competitive prices.",
            contactEmail: "info@techhub.ug",
            contactPhone: "+256 700 123 456",
            contactAddress: "123 Tech Street, Kampala"
        };
        let adminPassword = localStorage.getItem('adminPassword') || "admin123";

        // Initialize sample data if empty
        if (orders.length === 0) {
            orders = [
                {
                    id: 1001,
                    customerId: 1,
                    customerName: "John Doe",
                    customerEmail: "john.doe@example.com",
                    customerPhone: "+256 700 123 456",
                    shippingAddress: "123 Main St, Kampala, Uganda",
                    items: [
                        { productId: 1, name: "iPhone 14 Pro", price: Math.round(999 * USD_TO_UGX), quantity: 1, image: "https://images.unsplash.com/photo-1592750475338-74b7b21085ab?ixlib=rb-1.2.1&auto=format&fit=crop&w=500&q=60" },
                        { productId: 6, name: "AirPods Pro", price: Math.round(249 * USD_TO_UGX), quantity: 1, image: "https://images.unsplash.com/photo-1600294037681-c80b4cb5b434?ixlib=rb-1.2.1&auto=format&fit=crop&w=500&q=60" }
                    ],
                    subtotal: Math.round(1248 * USD_TO_UGX),
                    shipping: Math.round(15 * USD_TO_UGX),
                    tax: Math.round(112.32 * USD_TO_UGX),
                    total: Math.round(1375.32 * USD_TO_UGX),
                    status: "processing",
                    date: new Date().toISOString().split('T')[0],
                    comments: "Please deliver before 5 PM"
                }
            ];
            localStorage.setItem('orders', JSON.stringify(orders));
        }

        if (customers.length === 0) {
            customers = [
                {
                    id: 1,
                    name: "John Doe",
                    email: "john.doe@example.com",
                    phone: "+256 700 123 456",
                    joinDate: new Date().toISOString().split('T')[0],
                    totalOrders: 1,
                    totalSpent: Math.round(1375.32 * USD_TO_UGX),
                    status: "active",
                    orders: [1001]
                }
            ];
            localStorage.setItem('customers', JSON.stringify(customers));
        }

        // DOM Elements
        const productsGrid = document.getElementById('productsGrid');
        const cartIcon = document.getElementById('cartIcon');
        const cartModal = document.getElementById('cartModal');
        const cartItems = document.getElementById('cartItems');
        const cartTotal = document.getElementById('cartTotal');
        const cartCount = document.querySelector('.cart-count');
        const wishlistIcon = document.getElementById('wishlistIcon');
        const wishlistCount = document.querySelector('.wishlist-count');
        const checkoutForm = document.getElementById('checkoutForm');
        const categoryBtns = document.querySelectorAll('.category-btn');
        const adminAccessBtn = document.getElementById('adminAccessBtn');
        const adminLoginModal = document.getElementById('adminLoginModal');
        const adminLoginBtn = document.getElementById('adminLoginBtn');
        const adminPanel = document.getElementById('adminPanel');
        const adminTabs = document.querySelectorAll('.admin-tab');
        const adminTabContents = document.querySelectorAll('.admin-tab-content');
        const adminLogoutBtn = document.getElementById('adminLogoutBtn');
        const userMenu = document.getElementById('userMenu');
        const userDropdown = document.getElementById('userDropdown');
        const loginBtn = document.getElementById('loginBtn');
        const registerBtn = document.getElementById('registerBtn');
        const logoutBtn = document.getElementById('logoutBtn');
        const authModal = document.getElementById('authModal');
        const loginSubmitBtn = document.getElementById('loginSubmitBtn');
        const registerSubmitBtn = document.getElementById('registerSubmitBtn');
        const contactForm = document.getElementById('contactForm');
        const newsletterForm = document.getElementById('newsletterForm');
        const chatToggle = document.getElementById('chatToggle');
        const chatBox = document.getElementById('chatBox');
        const chatInput = document.getElementById('chatInput');
        const chatMessages = document.getElementById('chatMessages');
        const quickViewModal = document.getElementById('quickViewModal');
        const closeModalButtons = document.querySelectorAll('.close-modal');

        // Format currency function
        function formatCurrency(amount) {
            return new Intl.NumberFormat('en-UG', {
                style: 'currency',
                currency: 'UGX',
                minimumFractionDigits: 0,
                maximumFractionDigits: 0
            }).format(amount);
        }

        // Initialize Website
        function initializeWebsite() {
            displayProducts();
            updateCart();
            updateUserInterface();
            updateWishlistCount();
            initializeChatBot();
            loadWebsiteSettings();
            updateAdminProductsList();
            updateCommentsList();
            updateMediaList();
            updateDashboard();
            updateOrdersList();
            updateCustomersList();
        }

        // All other JavaScript functions remain exactly the same...
        // [Rest of the JavaScript code remains unchanged]

        // Make sure to call initializeWebsite when DOM is loaded
        document.addEventListener('DOMContentLoaded', function() {
            initializeWebsite();
        });

    </script>
</body>
</html>
