<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>QUIRK TECHNOLOGY - ENQUIRY FORM</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    
    <style>
        /* Hide Blogger Navbar & Remove Top Spacing */
        #navbar-iframe,
        #b-navbar,
        .navbar,
        .Navbar {
            display: none !important;
            height: 0px !important;
            visibility: hidden !important;
        }

        html, body {
            margin-top: 0 !important;
            padding-top: 0 !important;
        }

        :root {
            --primary: #4f46e5;
            --primary-hover: #4338ca;
            --primary-light: rgba(79, 70, 229, 0.1);
            --accent: #06b6d4;
            --success: #10b981;
            --success-hover: #059669;
            --bg: #0f172a;
            --card-bg: rgba(255, 255, 255, 0.03);
            --card-border: rgba(255, 255, 255, 0.08);
            --text-main: #f8fafc;
            --text-muted: #94a3b8;
            --input-bg: rgba(15, 23, 42, 0.6);
            --input-border: rgba(255, 255, 255, 0.1);
            --transition: all 0.25s cubic-bezier(0.4, 0, 0.2, 1);
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Inter', sans-serif;
            background: radial-gradient(circle at 50% 0%, #1e1b4b 0%, var(--bg) 70%);
            color: var(--text-main);
            line-height: 1.5;
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 24px 16px;
            overflow-x: hidden;
        }

        /* Decorative Background Orbs */
        body::before, body::after {
            content: '';
            position: absolute;
            width: 300px;
            height: 300px;
            border-radius: 50%;
            background: var(--primary);
            filter: blur(120px);
            opacity: 0.15;
            z-index: -1;
        }
        body::before { top: 10%; left: 10%; }
        body::after { bottom: 10%; right: 10%; background: var(--accent); }

        .form-container {
            background: var(--card-bg);
            backdrop-filter: blur(20px);
            -webkit-backdrop-filter: blur(20px);
            border: 1px solid var(--card-border);
            width: 100%;
            max-width: 520px;
            padding: 3rem 2.5rem;
            border-radius: 24px;
            box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.5);
            text-align: center;
            position: relative;
            animation: fadeIn 0.6s cubic-bezier(0.16, 1, 0.3, 1);
        }

        .logo {
            width: 100%;
            margin-bottom: 0.5rem;
            font-weight: 800;
            font-size: 2.2rem;
            letter-spacing: -0.05em;
            background: linear-gradient(135deg, #a5b4fc 0%, #22d3ee 100%);
            -webkit-background-clip: text;
            background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        .logo span {
            display: block;
            font-size: 1.1rem;
            font-weight: 600;
            letter-spacing: 0.2em;
            color: var(--text-muted);
            -webkit-text-fill-color: initial;
            margin-top: 0.25rem;
            opacity: 0.8;
        }

        .sub-title {
            margin: 0 0 2.5rem;
            font-size: 0.95rem;
            color: var(--text-muted);
            font-weight: 400;
        }

        .form-group {
            margin-bottom: 1.5rem;
            text-align: left;
        }

        label {
            display: block;
            margin-bottom: 0.5rem;
            font-weight: 500;
            color: #e2e8f0;
            font-size: 0.85rem;
            letter-spacing: 0.02em;
        }

        .input-wrapper {
            position: relative;
            border-radius: 12px;
            transition: var(--transition);
        }

        input, textarea {
            width: 100%;
            padding: 0.85rem 1rem 0.85rem 2.75rem;
            border: 1px solid var(--input-border);
            border-radius: 12px;
            font-size: 0.95rem;
            font-family: inherit;
            color: var(--text-main);
            background-color: var(--input-bg);
            transition: var(--transition);
        }

        input::placeholder, textarea::placeholder {
            color: #475569;
        }

        input:focus, textarea:focus {
            border-color: var(--primary);
            outline: none;
            box-shadow: 0 0 0 4px rgba(79, 70, 229, 0.25);
            background-color: rgba(15, 23, 42, 0.8);
        }

        .input-icon, .textarea-icon {
            position: absolute;
            left: 1.1rem;
            color: #64748b;
            font-size: 0.95rem;
            transition: var(--transition);
            pointer-events: none;
        }

        .input-icon {
            top: 50%;
            transform: translateY(-50%);
        }

        .textarea-icon {
            top: 1.05rem;
        }

        input:focus + .input-icon, 
        textarea:focus + .textarea-icon {
            color: var(--accent);
        }

        .location-btn {
            background-color: var(--primary-light);
            color: #a5b4fc;
            border: 1px solid rgba(79, 70, 229, 0.3);
            border-radius: 10px;
            padding: 0.6rem 1rem;
            font-size: 0.85rem;
            font-weight: 500;
            cursor: pointer;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            margin-top: 0.75rem;
            transition: var(--transition);
            width: 100%;
            font-family: inherit;
        }

        .location-btn i {
            margin-right: 0.5rem;
            font-size: 0.8rem;
        }

        .location-btn:hover {
            background-color: var(--primary);
            color: white;
            border-color: transparent;
        }

        .location-btn:disabled {
            opacity: 0.6;
            cursor: not-allowed;
        }

        button[type="submit"] {
            background: linear-gradient(135deg, var(--success) 0%, var(--success-hover) 100%);
            color: #ffffff;
            border: none;
            border-radius: 12px;
            padding: 1.1rem;
            font-size: 1rem;
            font-weight: 600;
            letter-spacing: 0.02em;
            cursor: pointer;
            transition: var(--transition);
            width: 100%;
            margin-top: 1.5rem;
            display: flex;
            align-items: center;
            justify-content: center;
            font-family: inherit;
            box-shadow: 0 4px 20px rgba(16, 185, 129, 0.2);
        }

        button[type="submit"] i {
            margin-right: 0.75rem;
            font-size: 1.2rem;
        }

        button[type="submit"]:hover {
            transform: translateY(-2px);
            box-shadow: 0 8px 25px rgba(16, 185, 129, 0.4);
        }

        button[type="submit"]:active {
            transform: translateY(0);
        }

        button[type="submit"]:disabled {
            opacity: 0.7;
            cursor: not-allowed;
            transform: none;
        }

        .form-footer {
            margin-top: 1.75rem;
            font-size: 0.75rem;
            color: var(--text-muted);
            line-height: 1.6;
            opacity: 0.8;
        }

        textarea {
            min-height: 110px;
            resize: vertical;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(30px); }
            to { opacity: 1; transform: translateY(0); }
        }

        @media (max-width: 480px) {
            .form-container {
                padding: 2rem 1.5rem;
                border-radius: 20px;
            }
            .logo {
                font-size: 1.8rem;
            }
        }
    </style>
</head>
<body>

<div class="form-container">
    <div class="logo">
        QUIRK<br>
        <span>TECHNOLOGY</span>
    </div>
    <p class="sub-title">Fill out the form below and we'll get back to you shortly</p>
    
    <form id="enquiryForm">
        <div class="form-group">
            <label for="name">Your Name</label>
            <div class="input-wrapper">
                <input type="text" id="name" placeholder="John Doe" required>
                <i class="fas fa-user input-icon"></i>
            </div>
        </div>
        
        <div class="form-group">
            <label for="email">Email Address</label>
            <div class="input-wrapper">
                <input type="email" id="email" placeholder="john@example.com" required>
                <i class="fas fa-envelope input-icon"></i>
            </div>
        </div>
        
        <div class="form-group">
            <label for="contact">Contact Number</label>
            <div class="input-wrapper">
                <input type="tel" id="contact" placeholder="+91 9876543210" required>
                <i class="fas fa-phone input-icon"></i>
            </div>
        </div>
        
        <div class="form-group">
            <label for="company">Company Name (Optional)</label>
            <div class="input-wrapper">
                <input type="text" id="company" placeholder="Acme Inc.">
                <i class="fas fa-building input-icon"></i>
            </div>
        </div>
        
        <div class="form-group">
            <label for="address">Address (Optional)</label>
            <div class="input-wrapper">
                <input type="text" id="address" placeholder="123 Main Street">
                <i class="fas fa-map-marker-alt input-icon"></i>
            </div>
        </div>
        
        <div class="form-group">
            <label for="location">Current Location</label>
            <div class="input-wrapper">
                <input type="text" id="location" placeholder="City or exact address">
                <i class="fas fa-map-pin input-icon"></i>
            </div>
            <button type="button" class="location-btn" onclick="getLocation()">
                <i class="fas fa-location-arrow"></i> Get Current Location
            </button>
        </div>
        
        <div class="form-group">
            <label for="requirement">Your Requirement</label>
            <div class="input-wrapper">
                <textarea id="requirement" placeholder="Please describe your requirements in detail"></textarea>
                <i class="fas fa-edit textarea-icon"></i>
            </div>
        </div>
        
        <button type="submit">
            <i class="fab fa-whatsapp"></i> Send via WhatsApp
        </button>
        
        <p class="form-footer">
            Your information is secure and will only be used to contact you about your enquiry.
        </p>
    </form>
</div>

<script>
    // PASTE YOUR GOOGLE APPS SCRIPT WEB APP URL BELOW (keep the single quotes)
    const GOOGLE_SCRIPT_URL = 'https://script.google.com/macros/s/AKfycbwSxdjkyZuE6msU9mG6PAZEILp7b4j7g1oK4p7sk20aANBwjGW60-dFA3oFC-FjNnvB/exec';

    // Get current GPS location
    function getLocation() {
        const locationBtn = document.querySelector('.location-btn');
        const originalText = locationBtn.innerHTML;
        
        locationBtn.innerHTML = '<i class="fas fa-spinner fa-spin"></i> Locating...';
        locationBtn.disabled = true;
        
        if (navigator.geolocation) {
            navigator.geolocation.getCurrentPosition(
                position => {
                    const latitude = position.coords.latitude.toFixed(6);
                    const longitude = position.coords.longitude.toFixed(6);
                    document.getElementById("location").value = `Location (${latitude}, ${longitude}) - https://maps.google.com?q=${latitude},${longitude}`;
                    locationBtn.innerHTML = '<i class="fas fa-check-circle"></i> Location Captured';
                    setTimeout(() => {
                        locationBtn.innerHTML = originalText;
                        locationBtn.disabled = false;
                    }, 2000);
                },
                error => {
                    showError(error);
                    locationBtn.innerHTML = originalText;
                    locationBtn.disabled = false;
                },
                { timeout: 10000 }
            );
        } else {
            alert("Geolocation is not supported by this browser.");
            locationBtn.innerHTML = originalText;
            locationBtn.disabled = false;
        }
    }

    function showError(error) {
        let message = "Could not retrieve your location. ";
        switch(error.code) {
            case error.PERMISSION_DENIED:
                message += "You denied the request for geolocation.";
                break;
            case error.POSITION_UNAVAILABLE:
                message += "Location information is unavailable.";
                break;
            case error.TIMEOUT:
                message += "The request to get your location timed out.";
                break;
            default:
                message += "An unknown error occurred.";
                break;
        }
        alert(message);
    }

    // Save to Google Sheet + Send to WhatsApp
    document.getElementById('enquiryForm').addEventListener('submit', async function(event) {
        event.preventDefault();
        
        const submitBtn = event.target.querySelector('button[type="submit"]');
        const originalText = submitBtn.innerHTML;
        
        submitBtn.innerHTML = '<i class="fas fa-spinner fa-spin"></i> Saving & Preparing...';
        submitBtn.disabled = true;

        const formData = {
            name: document.getElementById("name").value,
            email: document.getElementById("email").value,
            contact: document.getElementById("contact").value,
            company: document.getElementById("company").value,
            address: document.getElementById("address").value,
            location: document.getElementById("location").value,
            requirement: document.getElementById("requirement").value
        };

        // 1. Save data to Google Sheet
        try {
            if (GOOGLE_SCRIPT_URL && GOOGLE_SCRIPT_URL !== 'PASTE_YOUR_WEB_APP_URL_HERE') {
                await fetch(GOOGLE_SCRIPT_URL, {
                    method: 'POST',
                    mode: 'no-cors',
                    headers: { 'Content-Type': 'application/json' },
                    body: JSON.stringify(formData)
                });
            }
        } catch (error) {
            console.error('Google Sheet save error:', error);
        }

        // 2. Open WhatsApp with pre-filled message
        const message = `📌 *New Inquiry* 📌%0A%0A` +
                      `👤 *Name:* ${encodeURIComponent(formData.name)}%0A` +
                      `📧 *Email:* ${encodeURIComponent(formData.email)}%0A` +
                      `📱 *Contact:* ${encodeURIComponent(formData.contact)}%0A` +
                      (formData.company ? `🏢 *Company:* ${encodeURIComponent(formData.company)}%0A` : '') +
                      (formData.address ? `🏠 *Address:* ${encodeURIComponent(formData.address)}%0A` : '') +
                      (formData.location ? `📍 *Location:* ${encodeURIComponent(formData.location)}%0A` : '') +
                      (formData.requirement ? `📝 *Requirement:* ${encodeURIComponent(formData.requirement)}%0A` : '') +
                      `%0A_This inquiry was sent via the Quirk Technology website_`;

        const isIOS = /iPad|iPhone|iPod/.test(navigator.userAgent) || (navigator.platform === 'MacIntel' && navigator.maxTouchPoints > 1);
        
        if (isIOS) {
            window.location.href = `whatsapp://send?phone=919424844228&text=${message}`;
            setTimeout(() => {
                if (!document.hidden) {
                    window.open(`https://api.whatsapp.com/send?phone=919424844228&text=${message}`, '_blank');
                }
            }, 1000);
        } else {
            window.open(`https://wa.me/919424844228?text=${message}`, '_blank').focus();
        }
        
        submitBtn.innerHTML = originalText;
        submitBtn.disabled = false;
    });
</script>

</body>
</html>
