# Wagtail Blog Project

This project is a **blog built using Wagtail and Django** with the default Wagtail styling. It demonstrates creating hierarchical pages, authors, tags, and image galleries in a professional content management setup. The project was initialized with the `wagtail start mysite` command.

---
**Wagtail Admin Dashboard**  
![Admin Dashboard](/admin_dash.png)

## Table of Contents

- [Introduction](#introduction)  
- [Features](#features)  
- [Installation](#installation)  
- [Running the Project](#running-the-project)  
- [Models](#models)  
- [Templates](#templates)  
- [Admin Interface](#admin-interface)  
- [Extending the Blog](#extending-the-blog)  

---

## Introduction

This project is a fully functional blog system built on **Wagtail CMS**. Wagtail provides a flexible content management interface for managing pages, rich text content, images, documents, and reusable snippets like authors. The project uses **default Wagtail styling**, making it easy to get started without custom CSS.

The blog follows a hierarchical structure:

- `BlogIndexPage`: The blog landing page containing all posts.  
- `BlogPage`: Individual blog posts with date, intro, body, authors, tags, and an optional gallery.  
- `BlogTagIndexPage`: Displays all posts filtered by tags.  

---

## Features

- **Hierarchical Page System**: Organize blog posts under a main blog index page.  
- **RichText Editing**: Blog content is editable in Wagtail's intuitive admin interface.  
- **Image Galleries**: Upload multiple images per blog post with captions.  
- **Authors Snippets**: Manage a reusable list of authors across multiple posts.  
- **Tags**: Filter blog posts by tags using `ClusterTaggableManager`.  
- **Template-based Rendering**: Pages rendered using standard Django templates.  

---

Models
BlogIndexPage

Contains an introduction field (RichTextField) and a custom context to display all published BlogPage children in reverse chronological order.

BlogPage

Fields: date, intro, body, authors, tags, and gallery_images.

Supports multiple authors using ParentalManyToManyField.

Supports tagging with ClusterTaggableManager.

Supports image galleries with BlogPageGalleryImage.

Method main_image() returns the first image in the gallery.

BlogPageGalleryImage

Allows attaching multiple images with captions to BlogPage posts.

Uses ParentalKey to maintain parent-child relationship.

Author (Snippet)

Reusable model for authors.

Fields: name and optional author_image.

Registered as a Wagtail snippet for easy management in the admin interface.

BlogTagIndexPage

Filters and displays blog posts by tag using a query parameter (?tag=).

Templates

All templates are built with Wagtail's default rendering conventions:

Home Page: home/home_page.html

Blog Index Page: blog/blog_index_page.html

Blog Post Page: blog/blog_page.html

Tag Index Page: blog/blog_tag_index_page.html

Templates use standard Django template inheritance and load Wagtail template tags:

{% load wagtailcore_tags wagtailimages_tags %}


Blog posts display authors, gallery images, and tags.

Blog index pages show post thumbnails and links to full posts.

Admin Interface

Manage pages, authors, blog posts, and tags from /admin.

Create and order gallery images in each blog post.

Use checkbox select for authors to assign multiple authors to a post.

Extending the Blog

Add new fields to BlogPage and update content_panels.

Extend templates with additional HTML, CSS, or JavaScript.

Integrate search functionality using Wagtail’s built-in search or Elasticsearch.

Add custom page types for other content sections like About, Contact, or Services.

References

Wagtail Documentation

Django Documentation

This project demonstrates a professional Wagtail blog setup with default styling, reusable snippets, tags, and hierarchical content management suitable for a startup or small production environment.