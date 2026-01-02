# rm-ng-star-rating

<p align="left">
<img src="https://img.shields.io/npm/v/rm-ng-star-rating.svg" alt="npm version">
<img src="https://img.shields.io/badge/Stability-production--ready-success" alt="Production ready">
<img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="license">
<img src="https://img.shields.io/badge/Angular-14%20to%2021-blue" alt="Angular support range">
<img src="https://img.shields.io/badge/Ivy-compatible-success" alt="Ivy compatible">
<img src="https://img.shields.io/badge/Standalone-supported-success" alt="Standalone API">
<img src="https://img.shields.io/badge/AOT-compatible-success" alt="AOT compatible">
<img src="https://img.shields.io/badge/SSR-compatible-success" alt="SSR compatible">
<img src="https://img.shields.io/badge/TypeScript-strict-success" alt="Strict TS">
<img src="https://img.shields.io/badge/tree--shaking-supported-success" alt="Tree-shakable">
<img src="https://img.shields.io/badge/Side%20Effects-none-success" alt="No side effects">
<img src="https://img.shields.io/badge/Linting-enabled-success" alt="Linting">
<img src="https://img.shields.io/badge/Tests-covered-success" alt="Tests">
<img src="https://img.shields.io/badge/Coverage-90%25-success" alt="Coverage">
<img src="https://img.shields.io/badge/A11y-WCAG%202.1-success" alt="Accessibility compliant">
<img src="https://img.shields.io/badge/API-documented-blue" alt="API docs">
<img src="https://img.shields.io/badge/Examples-available-success" alt="Examples">
<img src="https://img.shields.io/bundlephobia/minzip/rm-ng-star-rating" alt="minzipped size">
<img src="https://img.shields.io/badge/Dependencies-none-success" alt="No dependencies">
<img src="https://img.shields.io/npm/dw/rm-ng-star-rating" alt="weekly downloads">
<img src="https://img.shields.io/npm/dt/rm-ng-star-rating" alt="total downloads">
<img src="https://img.shields.io/npm/last-update/rm-ng-star-rating" alt="Last update">
<img src="https://img.shields.io/badge/Maintained-yes-success" alt="Maintained">
<img src="https://img.shields.io/badge/SemVer-compliant-blue" alt="SemVer">
<img src="https://img.shields.io/github/issues/malikrajat/rm-ng-star-rating" alt="Open issues">
<img src="https://img.shields.io/github/stars/malikrajat/rm-ng-star-rating" alt="GitHub stars">
</p>

## See It In Action

<div align="center">

  <img src="https://github.com/malikrajat/rm-ng-star-rating/blob/main/assets/star.gif" alt="rm-ng-star-rating Demo" width="800"/>

  <p><em>Interactive star rating with customizable colors and sizes (Full/Half) Star!</em></p>

</div>

---

`rm-ng-star-rating` is a lightweight, highly customizable Angular star rating component with zero dependencies. Built for modern Angular applications with full TypeScript support, standalone component architecture, and optimized for performance.


---

## Table of Contents

- [Features](#features)
- [Live Demo](#live-demo)
- [Why This Library?](#why-this-library)
- [Installation](#installation)
- [Quick Start](#quick-start)
- [API Reference](#api-reference)
- [Usage Examples](#usage-examples)
- [Best Practices](#best-practices)
- [Advanced Configuration](#advanced-configuration)
- [Browser Compatibility](#browser-compatibility)
- [Performance Optimization](#performance-optimization)
- [Troubleshooting](#troubleshooting)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [Other Libraries](#other-libraries)
- [Support](#support)
- [License](#license)

---

## Features

- **Half-Star Precision** - Support for half-star ratings for more accurate feedback
- **Fully Customizable** - Control colors, sizes, and star counts with ease
- **Read-Only Mode** - Display ratings without allowing user interaction
- **Lightweight** - Minimal dependencies with optimized bundle size
- **Standalone Component** - Works with Angular standalone architecture
- **Type-Safe** - Full TypeScript support with comprehensive type definitions
- **Responsive Design** - Works seamlessly across all device sizes
- **Angular 18+ Support** - Compatible with modern Angular versions
- **Event-Driven** - Real-time rating updates with change detection
- **Accessible** - Built with accessibility best practices in mind
- **Production Ready** - Battle-tested in real-world applications
- **Zero External Dependencies** - Pure Angular implementation

---

## Live Demo & Playground

### Try it yourself! Interactive demos available now:

<div align="center">

<table>
  <tr>
    <td align="center" width="50%">
      <a href="https://stackblitz.com/edit/stackblitz-starters-vzwa4w" target="_blank">
        <img src="https://img.shields.io/badge/⚡_StackBlitz_Demo-1976D2?style=for-the-badge&logo=stackblitz&logoColor=white" alt="StackBlitz Demo"/>
      </a>
      <br/><br/>
      <sub><b>Interactive Playground</b></sub><br/>
      <sub>Try all features live in your browser</sub>
    </td>
    <td align="center" width="50%">
      <a href="https://github.com/malikrajat/rm-ng-star-rating/tree/main/examples" target="_blank">
        <img src="https://img.shields.io/badge/📚_Code_Examples-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub Examples"/>
      </a>
      <br/><br/>
      <sub><b>Complete Examples</b></sub><br/>
      <sub>Copy-paste ready code samples</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <a href="https://www.npmjs.com/package/rm-ng-star-rating" target="_blank">
        <img src="https://img.shields.io/badge/📦_npm_Package-CB3837?style=for-the-badge&logo=npm&logoColor=white" alt="npm Package"/>
      </a>
      <br/><br/>
      <sub><b>npm Registry</b></sub><br/>
      <sub>Install and view package details</sub>
    </td>
    <td align="center" width="50%">
      <a href="https://github.com/malikrajat/rm-ng-star-rating" target="_blank">
        <img src="https://img.shields.io/badge/⭐_GitHub_Repo-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub Repository"/>
      </a>
      <br/><br/>
      <sub><b>Source Code</b></sub><br/>
      <sub>Star, fork, and contribute</sub>
    </td>
  </tr>
</table>

</div>

---

## Why This Library?

### The Problem

Most Angular star rating components either:
- Lack half-star precision for accurate ratings
- Don't support standalone components
- Have heavy dependencies and large bundle sizes
- Lack proper TypeScript support
- Have poor documentation for Angular integration

### The Solution

`rm-ng-star-rating` provides:

- **Half-Star Precision**: Accurate ratings with half-star increments
- **Standalone Architecture**: Built for modern Angular with standalone components
- **Lightweight**: Minimal footprint with zero external dependencies
- **Developer-Friendly**: Clear API, comprehensive examples, and excellent documentation

### Use Cases

- **Product Reviews** - Display and collect product ratings
- **Service Ratings** - Rate services, support, or experiences
- **Content Ratings** - Rate articles, videos, or other content
- **Skill Assessment** - Show skill levels or proficiency
- **Feedback Forms** - Collect user feedback with star ratings
- **E-commerce** - Display product ratings and allow reviews
- **Restaurant Reviews** - Rate food, service, and ambiance
- **Movie Ratings** - Show and collect movie ratings
- **Hotel Ratings** - Display accommodation ratings
- **Educational Assessment** - Rate courses or instructors

---

## Installation

### Step 1: Install the Package

Choose your preferred package manager:

```bash
# npm
npm install rm-ng-star-rating

# yarn
yarn add rm-ng-star-rating

# pnpm
pnpm add rm-ng-star-rating
```

### Dependencies Overview

| Dependency | Version | Purpose |
|------------|---------|---------|
| `@angular/core` | ^18.0.0+ | Angular framework |
| `@angular/common` | ^18.0.0+ | Angular common utilities |

**Minimum Requirements:** Angular 18+

---

## Quick Start

### Basic Implementation

Here's a minimal example to get you started:

```typescript
import { Component } from '@angular/core';
import { RmNgStarRatingComponent } from 'rm-ng-star-rating';

@Component({
  selector: 'app-rating-example',
  standalone: true,
  imports: [RmNgStarRatingComponent],
  template: `
    <div class="rating-container">
      <h3>Rate this product</h3>
      <rm-ng-star-rating
        [rating]="4"
        [starCount]="5"
        [color]="'#ffd700'"
        [size]="'32px'"
        [emptyColor]="'#e0e0e0'"
        [readOnly]="false"
        (ratingUpdated)="onRatingChanged($event)"
      ></rm-ng-star-rating>
      <p>Current rating: {{ currentRating }}</p>
    </div>
  `,
  styles: [`
    .rating-container {
      padding: 20px;
      text-align: center;
    }
  `]
})
export class RatingExampleComponent {
  currentRating = 4;

  onRatingChanged(rating: number): void {
    this.currentRating = rating;
    console.log('New rating:', rating);
  }
}
```

### Half-Star Rating

Enable half-star precision for more accurate ratings:

```typescript
import { Component } from '@angular/core';
import { RmNgStarRatingComponent } from 'rm-ng-star-rating';

@Component({
  selector: 'app-half-star-example',
  standalone: true,
  imports: [RmNgStarRatingComponent],
  template: `
    <rm-ng-star-rating
      [rating]="3.5"
      [starCount]="5"
      [allowHalf]="true"
      [color]="'#ffb400'"
      [size]="'28px'"
      (ratingUpdated)="onRatingChanged($event)"
    ></rm-ng-star-rating>
  `
})
export class HalfStarExampleComponent {
  onRatingChanged(rating: number): void {
    console.log('Rating with half stars:', rating);
  }
}
```

### Read-Only Display

Show ratings without allowing user interaction:

```typescript
import { Component } from '@angular/core';
import { RmNgStarRatingComponent } from 'rm-ng-star-rating';

@Component({
  selector: 'app-readonly-example',
  standalone: true,
  imports: [RmNgStarRatingComponent],
  template: `
    <div class="product-rating">
      <h4>Product Rating</h4>
      <rm-ng-star-rating
        [rating]="4.5"
        [starCount]="5"
        [allowHalf]="true"
        [readOnly]="true"
        [color]="'#ff6b6b'"
        [size]="'24px'"
      ></rm-ng-star-rating>
      <span>(4.5 out of 5)</span>
    </div>
  `
})
export class ReadonlyExampleComponent {}
```

---

## API Reference

### RmNgStarRatingComponent

The main component for displaying and collecting star ratings.

#### Input Properties

##### `[rating]`

**Type:** `number`  
**Default:** `0`  
**Description:** Current rating value to display. Supports decimal values for half-star ratings.

**Example:**
```html
<rm-ng-star-rating [rating]="3.5"></rm-ng-star-rating>
```

##### `[starCount]`

**Type:** `number`  
**Default:** `5`  
**Description:** Total number of stars to display.

**Example:**
```html
<rm-ng-star-rating [starCount]="10"></rm-ng-star-rating>
```

##### `[color]`

**Type:** `string`  
**Default:** `'yellow'`  
**Description:** Color of filled stars. Accepts any valid CSS color value.

**Example:**
```html
<rm-ng-star-rating [color]="'#ff6b6b'"></rm-ng-star-rating>
```

##### `[emptyColor]`

**Type:** `string`  
**Default:** `'lightgray'`  
**Description:** Color of empty stars. Accepts any valid CSS color value.

**Example:**
```html
<rm-ng-star-rating [emptyColor]="'#e0e0e0'"></rm-ng-star-rating>
```

##### `[size]`

**Type:** `string`  
**Default:** `'24px'`  
**Description:** Size of stars in pixels. Include 'px' in the value.

**Example:**
```html
<rm-ng-star-rating [size]="'32px'"></rm-ng-star-rating>
```

##### `[readOnly]`

**Type:** `boolean`  
**Default:** `false`  
**Description:** Whether the rating is read-only (display only) or interactive.

**Example:**
```html
<rm-ng-star-rating [readOnly]="true"></rm-ng-star-rating>
```

##### `[allowHalf]`

**Type:** `boolean`  
**Default:** `false`  
**Description:** Enable half-star ratings. Users can select half stars by clicking on the left side of a star.

**Example:**
```html
<rm-ng-star-rating [allowHalf]="true"></rm-ng-star-rating>
```

#### Output Events

##### `(ratingUpdated)`

**Type:** `EventEmitter<number>`  
**Description:** Emits the new rating value when changed by user interaction.

**Example:**
```typescript
onRatingChanged(rating: number): void {
  console.log('New rating:', rating);
  // Handle rating change
}
```

---

## Usage Examples

### Example 1: Product Review System

Perfect for e-commerce product ratings.

```typescript
import { Component } from '@angular/core';
import { CommonModule } from '@angular/common';
import { RmNgStarRatingComponent } from 'rm-ng-star-rating';

interface Product {
  id: number;
  name: string;
  rating: number;
  reviews: number;
}

@Component({
  selector: 'app-product-reviews',
  standalone: true,
  imports: [CommonModule, RmNgStarRatingComponent],
  template: `
    <div class="products-container">
      <h2>Product Reviews</h2>
      <div class="product-list">
        <div *ngFor="let product of products" class="product-card">
          <h3>{{ product.name }}</h3>
          <div class="rating-section">
            <rm-ng-star-rating
              [rating]="product.rating"
              [starCount]="5"
              [allowHalf]="true"
              [readOnly]="true"
              [color]="'#ffd700'"
              [size]="'24px'"
            ></rm-ng-star-rating>
            <span class="review-count">({{ product.reviews }} reviews)</span>
          </div>
        </div>
      </div>

      <div class="add-review">
        <h3>Rate this product</h3>
        <rm-ng-star-rating
          [rating]="userRating"
          [starCount]="5"
          [allowHalf]="true"
          [color]="'#ff6b6b'"
          [size]="'32px'"
          (ratingUpdated)="onUserRating($event)"
        ></rm-ng-star-rating>
        <p *ngIf="userRating > 0">Your rating: {{ userRating }} stars</p>
      </div>
    </div>
  `,
  styles: [`
    .products-container {
      padding: 20px;
      max-width: 1200px;
      margin: 0 auto;
    }
    .product-list {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
      gap: 20px;
      margin: 30px 0;
    }
    .product-card {
      padding: 20px;
      border: 1px solid #e0e0e0;
      border-radius: 8px;
      background: white;
    }
    .rating-section {
      display: flex;
      align-items: center;
      gap: 10px;
      margin: 10px 0;
    }
    .review-count {
      color: #666;
      font-size: 14px;
    }
    .add-review {
      margin-top: 40px;
      padding: 30px;
      border: 2px solid #f0f0f0;
      border-radius: 12px;
      text-align: center;
      background: #fafafa;
    }
  `]
})
export class ProductReviewsComponent {
  products: Product[] = [
    { id: 1, name: 'Wireless Headphones', rating: 4.5, reviews: 128 },
    { id: 2, name: 'Smart Watch', rating: 4.0, reviews: 89 },
    { id: 3, name: 'Laptop Stand', rating: 4.8, reviews: 234 },
    { id: 4, name: 'USB-C Hub', rating: 3.5, reviews: 56 }
  ];

  userRating = 0;

  onUserRating(rating: number): void {
    this.userRating = rating;
    console.log('User rated:', rating);
    // Submit rating to backend
  }
}
```

### Example 2: Skill Assessment Dashboard

Display skill levels with customizable ratings.

```typescript
import { Component } from '@angular/core';
import { CommonModule } from '@angular/common';
import { RmNgStarRatingComponent } from 'rm-ng-star-rating';

interface Skill {
  name: string;
  level: number;
  category: string;
}

@Component({
  selector: 'app-skills-dashboard',
  standalone: true,
  imports: [CommonModule, RmNgStarRatingComponent],
  template: `
    <div class="skills-container">
      <h2>Skills Assessment</h2>
      
      <div class="skills-section">
        <h3>Technical Skills</h3>
        <div class="skill-item" *ngFor="let skill of technicalSkills">
          <div class="skill-info">
            <span class="skill-name">{{ skill.name }}</span>
            <span class="skill-level">{{ skill.level }}/5</span>
          </div>
          <rm-ng-star-rating
            [rating]="skill.level"
            [starCount]="5"
            [allowHalf]="true"
            [readOnly]="false"
            [color]="'#4caf50'"
            [size]="'28px'"
            (ratingUpdated)="onSkillUpdate(skill, $event)"
          ></rm-ng-star-rating>
        </div>
      </div>

      <div class="skills-section">
        <h3>Soft Skills</h3>
        <div class="skill-item" *ngFor="let skill of softSkills">
          <div class="skill-info">
            <span class="skill-name">{{ skill.name }}</span>
            <span class="skill-level">{{ skill.level }}/5</span>
          </div>
          <rm-ng-star-rating
            [rating]="skill.level"
            [starCount]="5"
            [allowHalf]="true"
            [readOnly]="false"
            [color]="'#2196f3'"
            [size]="'28px'"
            (ratingUpdated)="onSkillUpdate(skill, $event)"
          ></rm-ng-star-rating>
        </div>
      </div>
    </div>
  `,
  styles: [`
    .skills-container {
      padding: 30px;
      max-width: 800px;
      margin: 0 auto;
    }
    .skills-section {
      margin: 30px 0;
      padding: 20px;
      background: white;
      border-radius: 12px;
      box-shadow: 0 2px 8px rgba(0,0,0,0.1);
    }
    .skills-section h3 {
      margin-bottom: 20px;
      color: #333;
    }
    .skill-item {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 15px;
      margin: 10px 0;
      border: 1px solid #f0f0f0;
      border-radius: 8px;
    }
    .skill-info {
      display: flex;
      flex-direction: column;
      gap: 5px;
    }
    .skill-name {
      font-weight: 500;
      color: #333;
    }
    .skill-level {
      font-size: 12px;
      color: #666;
    }
  `]
})
export class SkillsDashboardComponent {
  technicalSkills: Skill[] = [
    { name: 'Angular', level: 4.5, category: 'Frontend' },
    { name: 'TypeScript', level: 4.0, category: 'Programming' },
    { name: 'RxJS', level: 3.5, category: 'Reactive Programming' },
    { name: 'NgRx', level: 3.0, category: 'State Management' }
  ];

  softSkills: Skill[] = [
    { name: 'Communication', level: 4.5, category: 'Interpersonal' },
    { name: 'Leadership', level: 4.0, category: 'Management' },
    { name: 'Problem Solving', level: 4.5, category: 'Analytical' },
    { name: 'Teamwork', level: 5.0, category: 'Collaboration' }
  ];

  onSkillUpdate(skill: Skill, newLevel: number): void {
    skill.level = newLevel;
    console.log(`${skill.name} updated to ${newLevel}`);
    // Save to backend
  }
}
```

### Example 3: Restaurant Review App

Collect ratings for different aspects of dining experience.

```typescript
import { Component } from '@angular/core';
import { CommonModule } from '@angular/common';
import { RmNgStarRatingComponent } from 'rm-ng-star-rating';

interface RatingCategory {
  name: string;
  rating: number;
  icon: string;
}

@Component({
  selector: 'app-restaurant-review',
  standalone: true,
  imports: [CommonModule, RmNgStarRatingComponent],
  template: `
    <div class="review-container">
      <h2>Rate Your Experience</h2>
      <p class="subtitle">The Italian Kitchen</p>

      <div class="rating-categories">
        <div *ngFor="let category of categories" class="category-card">
          <div class="category-header">
            <span class="category-icon">{{ category.icon }}</span>
            <h4>{{ category.name }}</h4>
          </div>
          <rm-ng-star-rating
            [rating]="category.rating"
            [starCount]="5"
            [allowHalf]="true"
            [color]="'#ff6b6b'"
            [size]="'32px'"
            (ratingUpdated)="onCategoryRating(category, $event)"
          ></rm-ng-star-rating>
        </div>
      </div>

      <div class="overall-rating">
        <h3>Overall Experience</h3>
        <div class="overall-stars">
          <rm-ng-star-rating
            [rating]="overallRating"
            [starCount]="5"
            [allowHalf]="true"
            [readOnly]="true"
            [color]="'#ffd700'"
            [size]="'48px'"
          ></rm-ng-star-rating>
          <span class="rating-value">{{ overallRating.toFixed(1) }}/5.0</span>
        </div>
      </div>

      <button class="submit-btn" (click)="submitReview()">
        Submit Review
      </button>
    </div>
  `,
  styles: [`
    .review-container {
      padding: 30px;
      max-width: 600px;
      margin: 0 auto;
      background: white;
      border-radius: 12px;
      box-shadow: 0 4px 12px rgba(0,0,0,0.1);
    }
    .subtitle {
      color: #666;
      margin-bottom: 30px;
    }
    .rating-categories {
      display: flex;
      flex-direction: column;
      gap: 20px;
      margin: 30px 0;
    }
    .category-card {
      padding: 20px;
      border: 1px solid #e0e0e0;
      border-radius: 8px;
      background: #fafafa;
    }
    .category-header {
      display: flex;
      align-items: center;
      gap: 10px;
      margin-bottom: 15px;
    }
    .category-icon {
      font-size: 24px;
    }
    .overall-rating {
      margin: 40px 0;
      padding: 30px;
      background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
      border-radius: 12px;
      text-align: center;
      color: white;
    }
    .overall-stars {
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 15px;
      margin-top: 20px;
    }
    .rating-value {
      font-size: 24px;
      font-weight: bold;
    }
    .submit-btn {
      width: 100%;
      padding: 15px;
      background: #4caf50;
      color: white;
      border: none;
      border-radius: 8px;
      font-size: 16px;
      font-weight: 500;
      cursor: pointer;
      transition: background 0.3s;
    }
    .submit-btn:hover {
      background: #45a049;
    }
  `]
})
export class RestaurantReviewComponent {
  categories: RatingCategory[] = [
    { name: 'Food Quality', rating: 0, icon: '🍽️' },
    { name: 'Service', rating: 0, icon: '👨‍🍳' },
    { name: 'Ambiance', rating: 0, icon: '✨' },
    { name: 'Value for Money', rating: 0, icon: '💰' }
  ];

  get overallRating(): number {
    const sum = this.categories.reduce((acc, cat) => acc + cat.rating, 0);
    return sum / this.categories.length;
  }

  onCategoryRating(category: RatingCategory, rating: number): void {
    category.rating = rating;
    console.log(`${category.name} rated: ${rating}`);
  }

  submitReview(): void {
    console.log('Review submitted:', {
      categories: this.categories,
      overall: this.overallRating
    });
    // Submit to backend
  }
}
```

### Example 4: Course Rating System

Educational platform with course ratings.

```typescript
import { Component } from '@angular/core';
import { CommonModule } from '@angular/common';
import { RmNgStarRatingComponent } from 'rm-ng-star-rating';

interface Course {
  id: number;
  title: string;
  instructor: string;
  rating: number;
  students: number;
  image: string;
}

@Component({
  selector: 'app-course-ratings',
  standalone: true,
  imports: [CommonModule, RmNgStarRatingComponent],
  template: `
    <div class="courses-container">
      <h2>Popular Courses</h2>
      
      <div class="courses-grid">
        <div *ngFor="let course of courses" class="course-card">
          <div class="course-image">
            <img [src]="course.image" [alt]="course.title">
          </div>
          <div class="course-content">
            <h3>{{ course.title }}</h3>
            <p class="instructor">By {{ course.instructor }}</p>
            
            <div class="rating-info">
              <rm-ng-star-rating
                [rating]="course.rating"
                [starCount]="5"
                [allowHalf]="true"
                [readOnly]="true"
                [color]="'#f39c12'"
                [size]="'20px'"
              ></rm-ng-star-rating>
              <span class="rating-text">
                {{ course.rating.toFixed(1) }} ({{ course.students }} students)
              </span>
            </div>
          </div>
        </div>
      </div>
    </div>
  `,
  styles: [`
    .courses-container {
      padding: 30px;
      max-width: 1200px;
      margin: 0 auto;
    }
    .courses-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
      gap: 24px;
      margin-top: 30px;
    }
    .course-card {
      background: white;
      border-radius: 12px;
      overflow: hidden;
      box-shadow: 0 2px 8px rgba(0,0,0,0.1);
      transition: transform 0.3s, box-shadow 0.3s;
    }
    .course-card:hover {
      transform: translateY(-4px);
      box-shadow: 0 4px 16px rgba(0,0,0,0.15);
    }
    .course-image {
      width: 100%;
      height: 180px;
      overflow: hidden;
    }
    .course-image img {
      width: 100%;
      height: 100%;
      object-fit: cover;
    }
    .course-content {
      padding: 20px;
    }
    .course-content h3 {
      margin: 0 0 10px 0;
      font-size: 18px;
      color: #333;
    }
    .instructor {
      color: #666;
      font-size: 14px;
      margin: 0 0 15px 0;
    }
    .rating-info {
      display: flex;
      align-items: center;
      gap: 10px;
    }
    .rating-text {
      font-size: 14px;
      color: #666;
    }
  `]
})
export class CourseRatingsComponent {
  courses: Course[] = [
    {
      id: 1,
      title: 'Angular Complete Guide',
      instructor: 'John Doe',
      rating: 4.7,
      students: 12453,
      image: 'https://via.placeholder.com/300x180?text=Angular'
    },
    {
      id: 2,
      title: 'TypeScript Masterclass',
      instructor: 'Jane Smith',
      rating: 4.9,
      students: 8234,
      image: 'https://via.placeholder.com/300x180?text=TypeScript'
    },
    {
      id: 3,
      title: 'RxJS in Practice',
      instructor: 'Mike Johnson',
      rating: 4.5,
      students: 6712,
      image: 'https://via.placeholder.com/300x180?text=RxJS'
    },
    {
      id: 4,
      title: 'Web Development Bootcamp',
      instructor: 'Sarah Williams',
      rating: 4.8,
      students: 15678,
      image: 'https://via.placeholder.com/300x180?text=Web+Dev'
    }
  ];
}
```

---

## Best Practices

### Component Design

#### Recommended Approaches

```typescript
// 1. Use appropriate star counts
// 5 stars for general ratings
<rm-ng-star-rating [starCount]="5"></rm-ng-star-rating>

// 10 stars for more granular feedback
<rm-ng-star-rating [starCount]="10"></rm-ng-star-rating>

// 2. Enable half-stars for precision
<rm-ng-star-rating [allowHalf]="true"></rm-ng-star-rating>

// 3. Use read-only mode for display
<rm-ng-star-rating [readOnly]="true"></rm-ng-star-rating>

// 4. Provide visual feedback
<rm-ng-star-rating 
  [color]="'#ffd700'" 
  [emptyColor]="'#e0e0e0'"
></rm-ng-star-rating>

// 5. Handle rating changes
onRatingChanged(rating: number): void {
  // Save to state/backend
  this.currentRating = rating;
}
```

#### Things to Avoid

```typescript
// Don't: Use inconsistent star counts in same context
// Instead: Use same star count for comparable items

// Don't: Allow editing of other users' ratings
<rm-ng-star-rating [readOnly]="!isCurrentUser"></rm-ng-star-rating>

// Don't: Forget to handle rating updates
// Always implement (ratingUpdated) handler

// Don't: Use tiny or huge sizes
// Keep sizes readable: 20px - 40px range
```

### Styling Guidelines

```css
/* Recommended container styles */
.rating-container {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 10px;
}

/* Add context with text */
.rating-label {
  font-size: 14px;
  color: #666;
  margin-right: 8px;
}

/* Responsive sizing */
@media (max-width: 768px) {
  rm-ng-star-rating {
    /* Component automatically responsive */
  }
}
```

### Accessibility Considerations

```typescript
// Add descriptive labels
<div role="group" aria-label="Product rating">
  <rm-ng-star-rating
    [rating]="4.5"
    [starCount]="5"
    (ratingUpdated)="onRatingChanged($event)"
  ></rm-ng-star-rating>
</div>

// Provide text alternative
<rm-ng-star-rating [rating]="4.5"></rm-ng-star-rating>
<span class="sr-only">4.5 out of 5 stars</span>
```

### Performance Tips

```typescript
// 1. Use OnPush change detection
@Component({
  changeDetection: ChangeDetectionStrategy.OnPush
})

// 2. Avoid unnecessary re-renders
// Use trackBy with ngFor
trackByCourse(index: number, course: Course): number {
  return course.id;
}

// 3. Lazy load ratings for long lists
// Load ratings when items come into viewport
```

---

## Advanced Configuration

### Dynamic Color Schemes

```typescript
import { Component } from '@angular/core';
import { RmNgStarRatingComponent } from 'rm-ng-star-rating';

@Component({
  selector: 'app-dynamic-colors',
  standalone: true,
  imports: [RmNgStarRatingComponent],
  template: `
    <rm-ng-star-rating
      [rating]="rating"
      [color]="getColorByRating(rating)"
      [size]="'32px'"
      (ratingUpdated)="onRatingChanged($event)"
    ></rm-ng-star-rating>
  `
})
export class DynamicColorsComponent {
  rating = 3;

  getColorByRating(rating: number): string {
    if (rating >= 4.5) return '#4caf50'; // Excellent - Green
    if (rating >= 3.5) return '#ffd700'; // Good - Gold
    if (rating >= 2.5) return '#ff9800'; // Average - Orange
    return '#f44336'; // Poor - Red
  }

  onRatingChanged(rating: number): void {
    this.rating = rating;
  }
}
```

### Custom Size Scales

```typescript
@Component({
  selector: 'app-size-variants',
  standalone: true,
  imports: [RmNgStarRatingComponent],
  template: `
    <div class="size-demo">
      <!-- Small -->
      <rm-ng-star-rating [size]="'16px'" [rating]="4"></rm-ng-star-rating>
      
      <!-- Medium (default) -->
      <rm-ng-star-rating [size]="'24px'" [rating]="4"></rm-ng-star-rating>
      
      <!-- Large -->
      <rm-ng-star-rating [size]="'32px'" [rating]="4"></rm-ng-star-rating>
      
      <!-- Extra Large -->
      <rm-ng-star-rating [size]="'48px'" [rating]="4"></rm-ng-star-rating>
    </div>
  `
})
export class SizeVariantsComponent {}
```

### Responsive Rating Display

```typescript
@Component({
  selector: 'app-responsive-rating',
  standalone: true,
  imports: [RmNgStarRatingComponent],
  template: `
    <rm-ng-star-rating
      [rating]="rating"
      [size]="responsiveSize"
      [color]="'#ff6b6b'"
    ></rm-ng-star-rating>
  `
})
export class ResponsiveRatingComponent {
  rating = 4.5;

  get responsiveSize(): string {
    const width = window.innerWidth;
    if (width < 576) return '20px';  // Mobile
    if (width < 768) return '24px';  // Tablet
    if (width < 992) return '28px';  // Small desktop
    return '32px';                   // Large desktop
  }
}
```

---

## Browser Compatibility

### Angular Version Support

| Angular Version | Supported | Package Version |
|-----------------|-----------|-----------------|
| 18.x | Full | 1.x.x |
| 19.x | Full | 2.x.x |
| 20.x | Full | 3.x.x |
| 21.x | Full | Latest |

### Supported Browsers

| Browser | Version | Support Level | Notes |
|---------|---------|---------------|-------|
| Chrome | 90+ | Full Support | Recommended |
| Firefox | 88+ | Full Support | Works perfectly |
| Safari | 14+ | Full Support | iOS and macOS |
| Edge | 90+ | Full Support | Chromium-based |
| Opera | 76+ | Full Support | Works well |

### Mobile Support

- iOS Safari 14+
- Chrome for Android 90+
- Samsung Internet
- Mobile browsers with modern JavaScript support

### Not Supported

- Internet Explorer (all versions)
- Very old mobile browsers (pre-2020)

---

## Performance Optimization

### Bundle Size Impact

| Component | Size (Minified + Gzipped) |
|-----------|---------------------------|
| Component | ~3KB |
| Styles | ~1KB |
| **Total Impact** | **~4KB** |

### Optimization Tips

1. **Use OnPush Change Detection**
```typescript
@Component({
  changeDetection: ChangeDetectionStrategy.OnPush
})
```

2. **Lazy Load Components**
```typescript
const RatingComponent = await import('rm-ng-star-rating')
  .then(m => m.RmNgStarRatingComponent);
```

3. **Optimize Large Lists**
```typescript
<div *ngFor="let item of items; trackBy: trackById">
  <rm-ng-star-rating [rating]="item.rating"></rm-ng-star-rating>
</div>
```

4. **Use Read-Only When Appropriate**
```typescript
// Read-only mode is lighter for display-only ratings
<rm-ng-star-rating [readOnly]="true"></rm-ng-star-rating>
```

---

## Troubleshooting

### Common Issues and Solutions

#### Issue: Stars Not Displaying

**Solution:**
```typescript
// Ensure component is imported
import { RmNgStarRatingComponent } from 'rm-ng-star-rating';

@Component({
  imports: [RmNgStarRatingComponent] // Add to imports
})
```

#### Issue: Rating Changes Not Detected

**Solution:**
```typescript
// Implement proper event handler
onRatingChanged(rating: number): void {
  this.rating = rating;
  this.changeDetectorRef.detectChanges(); // If using OnPush
}
```

#### Issue: Half Stars Not Working

**Solution:**
```typescript
// Ensure allowHalf is set to true
<rm-ng-star-rating
  [allowHalf]="true"
  [rating]="3.5"
></rm-ng-star-rating>
```

#### Issue: Size Not Applied

**Solution:**
```typescript
// Include 'px' in size value
<rm-ng-star-rating [size]="'32px'"></rm-ng-star-rating>
// Not: [size]="32"
```

#### Issue: Color Not Changing

**Solution:**
```typescript
// Use valid CSS color values
<rm-ng-star-rating 
  [color]="'#ffd700'"  // Hex
  [color]="'rgb(255, 215, 0)'"  // RGB
  [color]="'gold'"  // Named color
></rm-ng-star-rating>
```

---

## Roadmap

### Current Status (v3.x)

- Half-star rating support
- Standalone component architecture
- Full TypeScript support
- Angular 18-21 compatibility
- Customizable colors and sizes

### Planned Features

#### Short-term (v3.x)

- [ ] Tooltip support showing rating value on hover
- [ ] Keyboard navigation support
- [ ] Custom star icons (hearts, thumbs, etc.)
- [ ] Animation options for rating changes
- [ ] RTL (Right-to-Left) support
- [ ] Decimal precision configuration

#### Medium-term (v4.x)

- [ ] Touch gesture support for mobile
- [ ] Rating distribution visualization
- [ ] Multi-criteria rating component
- [ ] Rating history tracking
- [ ] Export rating data utilities
- [ ] Advanced theming system

#### Long-term (v5.x)

- [ ] AI-powered rating suggestions
- [ ] Rating analytics dashboard
- [ ] Social sharing integration
- [ ] Rating verification system
- [ ] Multi-language support
- [ ] Accessibility enhancements

### Community Feedback

Help us prioritize features! Share your needs in our [Discussions](https://github.com/malikrajat/rm-ng-star-rating/discussions).

---

## Use Cases

- **E-commerce** - Product ratings and reviews
- **Restaurant Apps** - Food and service ratings
- **Educational Platforms** - Course and instructor ratings
- **Service Apps** - Service quality ratings
- **Content Platforms** - Article, video, and media ratings
- **Healthcare** - Patient satisfaction ratings
- **Real Estate** - Property ratings
- **Travel** - Hotel and destination ratings
- **Social Media** - Content engagement metrics
- **HR Systems** - Employee performance reviews

---

## Contributing

We welcome contributions from the community! Here's how you can help:

### How to Contribute

1. **Fork the Repository**
   ```bash
   git clone https://github.com/malikrajat/rm-ng-star-rating.git
   cd rm-ng-star-rating
   ```

2. **Create a Feature Branch**
   ```bash
   git checkout -b feature/your-feature-name
   ```

3. **Make Your Changes**
   - Write clean, documented code
   - Follow the existing code style
   - Add tests for new features

4. **Test Your Changes**
   ```bash
   npm install
   npm start    # Test in demo app
   npm test     # Run unit tests
   npm run lint # Check code quality
   ```

5. **Commit Your Changes**
   ```bash
   git commit -m "Add: your feature description"
   ```

6. **Push and Create PR**
   ```bash
   git push origin feature/your-feature-name
   ```
   Then open a Pull Request on GitHub

### Contribution Guidelines

- Follow [Angular Style Guide](https://angular.dev/style-guide)
- Write meaningful commit messages
- Update documentation for API changes
- Add tests for new features
- Keep PRs focused on a single feature/fix
- Ensure all tests pass before submitting

---

## Other Libraries

### UI Components

| Library | Description | npm Link |
| --- | --- | --- |
| **rm-range-slider** | Lightweight two-thumb range slider with tooltips and color customization | [![npm](https://img.shields.io/npm/v/rm-range-slider.svg)](https://www.npmjs.com/package/rm-range-slider) |
| **rm-ng-range-slider** | Angular-specific version of the dual range slider | [![npm](https://img.shields.io/npm/v/rm-ng-range-slider.svg)](https://www.npmjs.com/package/rm-ng-range-slider) |
| **rm-carousel** | Simple, responsive carousel component | [![npm](https://img.shields.io/npm/v/rm-carousel.svg)](https://www.npmjs.com/package/rm-carousel) |
| **rm-image-slider** | Minimal image slider with smooth transitions | [![npm](https://img.shields.io/npm/v/rm-image-slider.svg)](https://www.npmjs.com/package/rm-image-slider) |

---

### PDF & Export Libraries

| Library | Description | npm Link |
| --- | --- | --- |
| **rm-ng-export-to-csv** | Export JSON data to CSV with zero dependencies | [![npm](https://img.shields.io/npm/v/rm-ng-export-to-csv.svg)](https://www.npmjs.com/package/rm-ng-export-to-csv) |
| **@codewithrajat/rm-ng-pdf-export** | Image-based PDF export tool for Angular applications | [![npm](https://img.shields.io/npm/v/@codewithrajat/rm-ng-pdf-export.svg)](https://www.npmjs.com/package/@codewithrajat/rm-ng-pdf-export) |
| **@codewithrajat/rm-ng-structure-pdf** | Generate structured PDFs for reports, invoices, or documents | [![npm](https://img.shields.io/npm/v/@codewithrajat/rm-ng-structure-pdf.svg)](https://www.npmjs.com/package/@codewithrajat/rm-ng-structure-pdf) |

---

### Utility Libraries

| Library | Description | npm Link |
| --- | --- | --- |
| **rm-ng-device-detection** | Detect device type, OS, and browser in Angular | [![npm](https://img.shields.io/npm/v/rm-ng-device-detection.svg)](https://www.npmjs.com/package/rm-ng-device-detection) |
| **rm-colorful-console-logger** | Stylish multi-color console logger for better debugging | [![npm](https://img.shields.io/npm/v/rm-colorful-console-logger.svg)](https://www.npmjs.com/package/rm-colorful-console-logger) |

---

### Notifications

| Library | Description | npm Link |
| --- | --- | --- |
| **rm-pushnotify** | Lightweight push-style toast notification utility | [![npm](https://img.shields.io/npm/v/rm-pushnotify.svg)](https://www.npmjs.com/package/rm-pushnotify) |

---

### Meta & Personal Branding

| Library | Description | npm Link |
| --- | --- | --- |
| **about-rajat** | Developer portfolio package for branding and quick personal info | [![npm](https://img.shields.io/npm/v/about-rajat.svg)](https://www.npmjs.com/package/about-rajat) |

---

### All Packages

Browse all my packages:
- [npm: @codewithrajat](https://www.npmjs.com/~codewithrajat)
- [npm: rajatmalik](https://www.npmjs.com/~rajatmalik)
- [GitHub: @malikrajat](https://github.com/malikrajat?tab=repositories)

---

## Support and Community

### Getting Help

Need assistance? We're here to help!

| Support Channel | Link | Best For |
|----------------|------|----------|
| Bug Reports | [Report Bug](https://github.com/malikrajat/rm-ng-star-rating/issues/new?template=bug_report.md) | Technical issues |
| Feature Requests | [Request Feature](https://github.com/malikrajat/rm-ng-star-rating/issues/new?template=feature_request.md) | New features |
| Discussions | [Join Discussion](https://github.com/malikrajat/rm-ng-star-rating/discussions) | General questions |
| Email | [mr.rajatmalik@gmail.com](mailto:mr.rajatmalik@gmail.com?subject=rm-ng-star-rating%20Support) | Direct support |

### Documentation

- [GitHub Repository](https://github.com/malikrajat/rm-ng-star-rating)
- [npm Package](https://www.npmjs.com/package/rm-ng-star-rating)
- [Live Demo](https://stackblitz.com/edit/stackblitz-starters-vzwa4w)
- [Changelog](https://github.com/malikrajat/rm-ng-star-rating/blob/main/CHANGELOG.md)

### Community

- Star the repository to show support
- Watch for updates and new releases
- Share your use cases and feedback
- Contribute code or documentation

---

## Changelog

See [CHANGELOG.md](https://github.com/malikrajat/rm-ng-star-rating/blob/main/CHANGELOG.md) for release history and updates.

---

## License

This project is licensed under the MIT License - see the [LICENSE](https://github.com/malikrajat/rm-ng-star-rating/blob/main/LICENSE) file for details.

**TL;DR:** You can use this library freely in commercial and personal projects.

### MIT License Summary

**You can:**
- Use commercially
- Modify the code
- Distribute
- Use privately

**You must:**
- Include the license and copyright notice

**You cannot:**
- Hold the author liable

---

## Acknowledgments

This library wouldn't be possible without:

- **[Angular Team](https://angular.io/)** - Amazing framework and ecosystem
- **Community Contributors** - Thank you for feedback and improvements
- **Open Source Community** - For inspiration and best practices

Special thanks to everyone who has starred, used, or contributed to this project!

---

## FAQ

**Q: Can I use custom icons instead of stars?**

A: Custom icon support is planned for v4.x. Currently, the component uses star icons. Check the roadmap for updates.

**Q: Does this work with Angular forms (Reactive/Template-driven)?**

A: Yes! You can bind the rating value to form controls and listen to `(ratingUpdated)` to update your form.

**Q: Can I display ratings in read-only mode?**

A: Yes, set `[readOnly]="true"` to display ratings without allowing user interaction.

**Q: How do I implement half-star ratings?**

A: Set `[allowHalf]="true"` on the component. Users can click the left side of a star for half-star ratings.

**Q: Can I change the number of stars displayed?**

A: Yes, use the `[starCount]` input to set any number of stars (typically 5 or 10).

**Q: Does this work with server-side rendering (SSR)?**

A: Yes, the component is compatible with Angular Universal and SSR applications.

**Q: Can I customize the star colors?**

A: Yes, use `[color]` for filled stars and `[emptyColor]` for empty stars. Accepts any valid CSS color.

**Q: How do I handle rating updates?**

A: Listen to the `(ratingUpdated)` event which emits the new rating value whenever it changes.

**Q: Is this component accessible?**

A: The component follows accessibility best practices. You can enhance it further by adding appropriate ARIA labels.

**Q: Can I use this in a commercial project?**

A: Yes, the library is MIT licensed and can be used freely in commercial projects.

---

## Author

**Rajat Malik**

Full-stack developer passionate about creating developer-friendly tools and libraries.

- Website: [rajatmalik.dev](https://rajatmalik.dev)
- Email: [mr.rajatmalik@gmail.com](mailto:mr.rajatmalik@gmail.com)
- LinkedIn: [errajatmalik](https://linkedin.com/in/errajatmalik)
- GitHub: [@malikrajat](https://github.com/malikrajat)
- npm: [@codewithrajat](https://www.npmjs.com/~codewithrajat)
- npm Other: [rajatmalik](https://www.npmjs.com/~rajatmalik)

---

## Support This Project

If **rm-ng-star-rating** has helped you build better Angular applications, please consider:

### Star This Repository

A star helps other developers discover this library!

[![GitHub stars](https://img.shields.io/github/stars/malikrajat/rm-ng-star-rating?style=social)](https://github.com/malikrajat/rm-ng-star-rating/stargazers)

### Why Your Star Matters

- Increases visibility in the Angular community
- Supports ongoing development and maintenance
- Encourages more open-source contributions
- Helps other developers find quality tools

---

## Statistics

[![npm downloads](https://img.shields.io/npm/dt/rm-ng-star-rating.svg)](https://www.npmjs.com/package/rm-ng-star-rating)
[![npm version](https://img.shields.io/npm/v/rm-ng-star-rating.svg)](https://www.npmjs.com/package/rm-ng-star-rating)
[![GitHub issues](https://img.shields.io/github/issues/malikrajat/rm-ng-star-rating.svg)](https://github.com/malikrajat/rm-ng-star-rating/issues)
[![GitHub stars](https://img.shields.io/github/stars/malikrajat/rm-ng-star-rating.svg?style=social)](https://github.com/malikrajat/rm-ng-star-rating/stargazers)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](https://github.com/malikrajat/rm-ng-star-rating/blob/main/LICENSE)

---

<p align="center">
  <b>Built with care for the Angular community</b>
</p>

<p align="center">
  <a href="https://github.com/malikrajat/rm-ng-star-rating/stargazers">Star on GitHub</a> •
  <a href="https://www.npmjs.com/package/rm-ng-star-rating">View on npm</a> •
  <a href="https://github.com/malikrajat/rm-ng-star-rating/issues">Report Issue</a> •
  <a href="https://stackblitz.com/edit/stackblitz-starters-vzwa4w">Try Demo</a>
</p>

<p align="center">
  Made with dedication by <a href="https://rajatmalik.dev">Rajat Malik</a>
</p>

