import React, { useState } from 'react';

export default function Contact() {
  const [formData, setFormData] = useState({
    name: '',
    email: '',
    message: ''
  });

  const [submitted, setSubmitted] = useState(false);

  const handleChange = (e) => {
    const { name, value } = e.target;
    setFormData(prev => ({
      ...prev,
      [name]: value
    }));
  };

  const handleSubmit = (e) => {
    e.preventDefault();
    // Handle form submission here (e.g., send to email service)
    console.log('Form submitted:', formData);
    setSubmitted(true);
    setFormData({ name: '', email: '', message: '' });
    
    setTimeout(() => {
      setSubmitted(false);
    }, 3000);
  };

  return (
    <section id="contact" className="contact">
      <div className="container">
        <h2>Get In Touch</h2>
        <p className="contact-subtitle">I'd love to hear from you. Send me a message!</p>
        
        <form className="contact-form" onSubmit={handleSubmit}>
          <div className="form-group">
            <input
              type="text"
              name="name"
              placeholder="Your Name"
              value={formData.name}
              onChange={handleChange}
              required
            />
          </div>
          
          <div className="form-group">
            <input
              type="email"
              name="email"
              placeholder="Your Email"
              value={formData.email}
              onChange={handleChange}
              required
            />
          </div>
          
          <div className="form-group">
            <textarea
              name="message"
              placeholder="Your Message"
              rows="5"
              value={formData.message}
              onChange={handleChange}
              required
            ></textarea>
          </div>
          
          <button type="submit" className="submit-button">Send Message</button>
          
          {submitted && (
            <p className="success-message">✓ Message sent successfully!</p>
          )}
        </form>

        <div className="contact-info">
          <p>📧 Email: <a href="mailto:hervebyiringiro92@gmail.com">hervebyiringiro92@gmail.com</a></p>
          <p>📱 Phone: <a href="tel:073930133">073930133</a></p>
          <p>🔗 LinkedIn: <a href="#">linkedin.com/in/yourprofile</a></p>
          <p>🐙 GitHub: <a href="#">github.com/yourprofile</a></p>
        </div>
      </div>
    </section>
  );
}
