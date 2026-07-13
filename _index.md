---
title: Hair Styling Portfolio
date: 2026-07-12
summary: Professional hair styling and coloring services portfolio.
type: landing
sections:
  - id: intro
    block: hero
    design:
        spacing:
          padding:
            - 6rem
            - 0
            - 6rem
            - 0
        css_class: relative overflow-hidden
        background:
          gradient:
            end: transparent
            size: "80% 80%"
            type: radial
            shape: ellipse
            start: primary-500
            position: "50% 40%"
        text_color_light: true
    content:
        text: "Offering modern haircuts, vibrant coloring, and personalized styling to bring out your best self."
        title: Transform Your Look with Professional Hair Styling
        trust:
          text: Trusted by over 200 happy clients
          stars: 5
        eyebrow: Expert Hair Styling
        primary_action:
          url: "#portfolio"
          text: View Portfolio
        secondary_action:
          url: "#contact"
          text: Contact Me
  - id: portfolio
    block: portfolio
    design:
        columns: 3
    content:
        count: 8
        title: Featured Work
        archive:
          text: View All Work
          enable: true
        buttons:
          - tag: "*"
            name: All
          - tag: Cuts
            name: Cuts
          - tag: Coloring
            name: Coloring
        filters:
          folders:
            - portfolio
        subtitle: A showcase of haircuts and color transformations
        default_button_index: 0
  - id: services
    block: features
    content:
        text: Hair styling and coloring services tailored to your style.
        items:
          - icon: hero/scissors
            name: Haircuts
            description: Precision cuts that suit your personality and lifestyle.
          - icon: hero/sparkles
            name: Hair Coloring
            description: Vibrant and long-lasting color treatments.
          - icon: hero/star
            name: Styling
            description: Elegant and casual styles for every occasion.
        title: Services
  - id: testimonials
    block: testimonials
    content:
        text: Hear what my clients have to say about their transformations.
        items:
          - name: Emily R.
            role: Satisfied Client
            text: "“I love my new haircut! It totally changed my confidence.”"
            image: people/emily.jpg
          - name: Sarah K.
            role: Happy Customer
            text: "“Professional, friendly, and talented stylist.”"
            image: people/sarah.jpg
          - name: Jason M.
            role: Regular Client
            text: "“Highly recommend for color work and stylish cuts!”"
            image: people/jason.jpg
        title: Client Testimonials
  - id: contact
    block: contact-info
    content:
        email: "contact@hairstylist.com"
        phone: (555) 123-4567
        title: Get in Touch
        social:
          - url: "https://instagram.com/hairstylist"
            icon: brands/instagram
          - url: "https://facebook.com/hairstylist"
            icon: brands/facebook
        address:
          lines:
            - 123 Beauty Lane
            - "Styletown, CA 90210"
        subtitle: "Book your appointment today!"
        show_form: true
        form_action: "https://formspree.io/f/yourformid"
        visit_title: Visit the Salon
        office_hours:
          - "Mon-Fri: 9am - 6pm"
          - "Sat: 10am - 4pm"
---
