<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>OpenView Installers - Support Request</title>
    <style>
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        body {
            background: linear-gradient(135deg, #1a2a6c, #b21f1f, #fdbb2d);
            color: #333;
            line-height: 1.6;
            padding: 20px;
            min-height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
        }
        
        .container {
            max-width: 800px;
            width: 100%;
        }
        
        header {
            text-align: center;
            margin-bottom: 30px;
            color: white;
            text-shadow: 1px 1px 3px rgba(0, 0, 0, 0.3);
        }
        
        header h1 {
            font-size: 2.5rem;
            margin-bottom: 10px;
        }
        
        header p {
            font-size: 1.2rem;
            opacity: 0.9;
        }
        
        .contact-info {
            background: rgba(255, 255, 255, 0.1);
            padding: 15px;
            border-radius: 8px;
            margin: 20px 0;
            text-align: center;
        }
        
        .contact-info a {
            color: white;
            text-decoration: none;
            margin: 0 10px;
            display: inline-block;
            font-weight: 600;
        }
        
        .contact-info a:hover {
            text-decoration: underline;
        }
        
        .form-container {
            background: white;
            border-radius: 10px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.2);
            padding: 30px;
            margin-bottom: 20px;
        }
        
        .form-section {
            margin-bottom: 30px;
            padding-bottom: 20px;
            border-bottom: 1px solid #eee;
        }
        
        .form-section:last-of-type {
            border-bottom: none;
        }
        
        .section-title {
            color: #1a2a6c;
            margin-bottom: 20px;
            padding-bottom: 10px;
            border-bottom: 2px solid #fdbb2d;
            font-size: 1.5rem;
        }
        
        .form-group {
            margin-bottom: 20px;
        }
        
        label {
            display: block;
            margin-bottom: 8px;
            font-weight: 600;
            color: #444;
        }
        
        input, select, textarea {
            width: 100%;
            padding: 12px 15px;
            border: 1px solid #ddd;
            border-radius: 5px;
            font-size: 16px;
            transition: border 0.3s, box-shadow 0.3s;
        }
        
        input:focus, select:focus, textarea:focus {
            border-color: #1a2a6c;
            box-shadow: 0 0 0 2px rgba(26, 42, 108, 0.2);
            outline: none;
        }
        
        textarea {
            min-height: 120px;
            resize: vertical;
        }
        
        .address-fields {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 15px;
        }
        
        .full-width {
            grid-column: 1 / -1;
        }
        
        .checkbox-group {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
            gap: 12px;
            margin-top: 10px;
        }
        
        .checkbox-item {
            display: flex;
            align-items: center;
        }
        
        .checkbox-item input {
            width: auto;
            margin-right: 10px;
        }
        
        .required {
            color: #e74c3c;
        }
        
        .submit-btn {
            display: block;
            width: 100%;
            padding: 15px;
            background: linear-gradient(to right, #1a2a6c, #b21f1f);
            color: white;
            border: none;
            border-radius: 5px;
            font-size: 18px;
            font-weight: 600;
            cursor: pointer;
            transition: transform 0.3s, box-shadow 0.3s;
        }
        
        .submit-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.2);
        }
        
        .whatsapp-btn {
            display: block;
            width: 100%;
            padding: 15px;
            background: linear-gradient(to right, #25D366, #128C7E);
            color: white;
            border: none;
            border-radius: 5px;
            font-size: 18px;
            font-weight: 600;
            cursor: pointer;
            text-align: center;
            text-decoration: none;
            margin-top: 15px;
            transition: transform 0.3s, box-shadow 0.3s;
        }
        
        .whatsapp-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.2);
        }
        
        .confirmation {
            display: none;
            background: #d4edda;
            color: #155724;
            padding: 15px;
            border-radius: 5px;
            margin-top: 20px;
            text-align: center;
        }
        
        footer {
            text-align: center;
            color: white;
            margin-top: 20px;
            font-size: 0.9rem;
            opacity: 0.8;
        }
        
        @media (max-width: 600px) {
            .form-container {
                padding: 20px;
            }
            
            header h1 {
                font-size: 2rem;
            }
            
            .checkbox-group {
                grid-template-columns: 1fr;
            }
            
            .address-fields {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <h1>OpenView Installers</h1>
            <p>Professional OpenView Installation & Support</p>
            
            <div class="contact-info">
                <a href="tel:0823969679">📞 082 396 9679</a>
            </div>
        </header>
        
        <div class="form-container">
            <form id="supportForm">
                <!-- Personal Details Section -->
                <div class="form-section">
                    <h2 class="section-title">Personal Details</h2>
                    
                    <div class="form-group">
                        <label for="name">Name <span class="required">*</span></label>
                        <input type="text" id="name" name="name" required>
                    </div>
                    
                    <div class="form-group">
                        <label for="surname">Surname <span class="required">*</span></label>
                        <input type="text" id="surname" name="surname" required>
                    </div>
                    
                    <div class="form-group">
                        <label for="phone">Phone Number <span class="required">*</span></label>
                        <input type="tel" id="phone" name="phone" required placeholder="e.g., 082 396 9679">
                    </div>
                </div>
                
                <!-- Service Request Section -->
                <div class="form-section">
                    <h2 class="section-title">Service Request</h2>
                    
                    <div class="form-group">
                        <label>What do you need assistance with? <span class="required">*</span></label>
                        <div class="checkbox-group">
                            <div class="checkbox-item">
                                <input type="checkbox" id="installation" name="assistance" value="Complete Installation">
                                <label for="installation">Openview Complete Installation</label>
                            </div>
                            <div class="checkbox-item">
                                <input type="checkbox" id="decoder" name="assistance" value="Openview Decoder">
                                <label for="decoder">Openview Decoder</label>
                            </div>
                            <div class="checkbox-item">
                                <input type="checkbox" id="setup" name="assistance" value="Decoder Setup">
                                <label for="setup">Openview Decoder Setup</label>
                            </div>
                            <div class="checkbox-item">
                                <input type="checkbox" id="alignment" name="assistance" value="Dish Alignment">
                                <label for="alignment">Dish Alignment</label>
                            </div>
                            <div class="checkbox-item">
                                <input type="checkbox" id="reinstall" name="assistance" value="Dish Reinstall">
                                <label for="reinstall">Dish Reinstall</label>
                            </div>
                            <div class="checkbox-item">
                                <input type="checkbox" id="signal" name="assistance" value="No Signal">
                                <label for="signal">No Signal Strength and Quality</label>
                            </div>
                        </div>
                    </div>
                    
                    <div class="form-group">
                        <label for="description">How can we assist you? <span class="required">*</span></label>
                        <textarea id="description" name="description" required placeholder="Please describe your issue in detail..."></textarea>
                    </div>
                </div>
                
                <!-- Address Section -->
                <div class="form-section">
                    <h2 class="section-title">Address Details</h2>
                    
                    <div class="form-group">
                        <label for="street">Street Address <span class="required">*</span></label>
                        <input type="text" id="street" name="street" required placeholder="House number and street name">
                    </div>
                    
                    <div class="address-fields">
                        <div class="form-group">
                            <label for="suburb">Suburb <span class="required">*</span></label>
                            <input type="text" id="suburb" name="suburb" required placeholder="e.g., Sandton">
                        </div>
                        
                        <div class="form-group">
                            <label for="city">City <span class="required">*</span></label>
                            <input type="text" id="city" name="city" required placeholder="e.g., Johannesburg">
                        </div>
                        
                        <div class="form-group">
                            <label for="province">Province <span class="required">*</span></label>
                            <select id="province" name="province" required>
                                <option value="">Select Province</option>
                                <option value="Eastern Cape">Eastern Cape</option>
                                <option value="Free State">Free State</option>
                                <option value="Gauteng">Gauteng</option>
                                <option value="KwaZulu-Natal">KwaZulu-Natal</option>
                                <option value="Limpopo">Limpopo</option>
                                <option value="Mpumalanga">Mpumalanga</option>
                                <option value="North West">North West</option>
                                <option value="Northern Cape">Northern Cape</option>
                                <option value="Western Cape">Western Cape</option>
                            </select>
                        </div>
                        
                        <div class="form-group">
                            <label for="postalCode">Postal Code <span class="required">*</span></label>
                            <input type="text" id="postalCode" name="postalCode" required placeholder="e.g., 2001">
                        </div>
                    </div>
                    
                    <div class="form-group full-width">
                        <label for="additionalInfo">Additional Location Information</label>
                        <textarea id="additionalInfo" name="additionalInfo" placeholder="Landmarks, complex name, gate codes, or any other helpful location details"></textarea>
                    </div>
                </div>
                
                <button type="submit" class="submit-btn">Submit Support Request</button>
                <a href="#" id="whatsappLink" class="whatsapp-btn">Send via WhatsApp</a>
                
                <div id="confirmation" class="confirmation">
                    Thank you! Your request has been submitted. We will contact you shortly.
                </div>
            </form>
        </div>
        
        <footer>
            <p>© 2025 OpenView Installers. We typically respond within 24 hours.</p>
        </footer>
    </div>

    <script>
        document.getElementById('supportForm').addEventListener('submit', function(e) {
            e.preventDefault();
            
            // Get form data
            const name = document.getElementById('name').value;
            const surname = document.getElementById('surname').value;
            const phone = document.getElementById('phone').value;
            const description = document.getElementById('description').value;
            const street = document.getElementById('street').value;
            const suburb = document.getElementById('suburb').value;
            const city = document.getElementById('city').value;
            const province = document.getElementById('province').value;
            const postalCode = document.getElementById('postalCode').value;
            const additionalInfo = document.getElementById('additionalInfo').value;
            
            // Format full address
            const fullAddress = `${street}, ${suburb}, ${city}, ${province}, ${postalCode}${additionalInfo ? '\n\nAdditional Info: ' + additionalInfo : ''}`;
            
            // Get selected assistance options
            const assistanceCheckboxes = document.querySelectorAll('input[name="assistance"]:checked');
            const assistanceOptions = Array.from(assistanceCheckboxes).map(cb => cb.value).join(', ');
            
            // Show confirmation message
            document.getElementById('confirmation').style.display = 'block';
            
            // In a real implementation, you would send this data to your server
            console.log('Form submission received:', {
                name: name,
                surname: surname,
                phone: phone,
                assistance: assistanceOptions,
                description: description,
                address: fullAddress
            });
            
            // Reset form
            setTimeout(() => {
                document.getElementById('supportForm').reset();
                document.getElementById('confirmation').style.display = 'none';
            }, 5000);
        });
        
        // WhatsApp integration
        document.getElementById('whatsappLink').addEventListener('click', function(e) {
            e.preventDefault();
            
            // Get form data
            const name = document.getElementById('name').value;
            const surname = document.getElementById('surname').value;
            const phone = document.getElementById('phone').value;
            const description = document.getElementById('description').value;
            const street = document.getElementById('street').value;
            const suburb = document.getElementById('suburb').value;
            const city = document.getElementById('city').value;
            const province = document.getElementById('province').value;
            const postalCode = document.getElementById('postalCode').value;
            const additionalInfo = document.getElementById('additionalInfo').value;
            
            // Format full address
            const fullAddress = `${street}, ${suburb}, ${city}, ${province}, ${postalCode}${additionalInfo ? '\nAdditional Info: ' + additionalInfo : ''}`;
            
            // Get selected assistance options
            const assistanceCheckboxes = document.querySelectorAll('input[name="assistance"]:checked');
            const assistanceOptions = Array.from(assistanceCheckboxes).map(cb => cb.value).join(', ');
            
            // Format for WhatsApp
            const whatsappMessage = 
                `*OPENVIEW SUPPORT REQUEST*\n\n` +
                `*Personal Details:*\n` +
                `Name: ${name} ${surname}\n` +
                `Phone: ${phone}\n\n` +
                `*Service Needed:*\n` +
                `${assistanceOptions || 'Not specified'}\n\n` +
                `*Description:*\n` +
                `${description}\n\n` +
                `*Address:*\n` +
                `${fullAddress}\n\n` +
                `*Submitted via OpenView Installers Form*`;
            
            // Encode for WhatsApp URL
            const encodedMessage = encodeURIComponent(whatsappMessage);
            
            // Use your WhatsApp number
            const whatsappNumber = "27823969679"; // South African format
            
            // Create WhatsApp URL
            const whatsappUrl = `https://wa.me/${whatsappNumber}?text=${encodedMessage}`;
            
            // Open WhatsApp
            window.open(whatsappUrl, '_blank');
        });
    </script>
</body>
</html>
