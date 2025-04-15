# Contributing to ID-Profanity-Filter

## Sidebar

- **🏠 [Home](/Home)**
- **🤝 Contributing**
  - [[Overview](https://github.com/SideeID/id-profanity-filter/wiki/_new#overview)](#overview)
  - [[Getting Started](https://github.com/SideeID/id-profanity-filter/wiki/_new#getting-started)](#getting-started)
  - [[Adding New Words](https://github.com/SideeID/id-profanity-filter/wiki/_new#adding-new-words)](#adding-new-words)
  - [[Contribution Guidelines](https://github.com/SideeID/id-profanity-filter/wiki/_new#contribution-guidelines)](#contribution-guidelines)
- **📋 Guides**
  - [[Word Structure](https://github.com/SideeID/id-profanity-filter/wiki/_new#word-structure)](#word-structure)
  - [[Commit Format](https://github.com/SideeID/id-profanity-filter/wiki/_new#commit-format)](#commit-format)
- **📬 [[Contact](https://github.com/SideeID/id-profanity-filter/wiki/_new#contact)](#contact)**

## Overview

Thank you for considering contributing to the ID-Profanity-Filter project! We welcome contributions that help improve our library's profanity detection capabilities.

## Getting Started

### 1. Fork & Clone the Repository

1. Fork the repository to your GitHub account
2. Clone your forked repository locally:

```bash
git clone https://github.com/your-username/id-profanity-filter.git
cd id-profanity-filter
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Create a New Branch

```bash
git switch -c add-new-profanity-words
```

## Word Structure

### Regional Classification

Words are grouped by their regional origin:

Location: `src/constants/regions/`

Supported regions include:
- `general.ts` - General Indonesian words
- `jawa.ts` - Javanese words
- `sunda.ts` - Sundanese words
- `betawi.ts` - Betawi words
- `batak.ts` - Batak words

### Category Classification

Location: `src/constants/categories/`

Words are categorized into:
- `sexual.ts` - Sexual content
- `insult.ts` - Insulting words
- `profanity.ts` - General profanity
- `slur.ts` - Derogatory terms
- `drugs.ts` - Drug-related terms
- `disgusting.ts` - Offensive words
- `blasphemy.ts` - Religious insults

## Adding New Words

### Word Entry Format

Each word should follow this TypeScript interface:

```typescript
{
  word: 'profane_word',      // Base form of the profane word
  category: 'insult',        // Word category
  region: 'region_name',     // Regional origin
  severity: 0.7,             // Severity level (0-1)
  aliases?: ['variation1', 'variation2'], // Optional word variations
  description?: 'Word explanation', // Optional description
  context?: 'Usage context'  // Optional usage context
}
```

### Example: Adding a New Word

```typescript
// Example: Adding a word to bali.ts
import { ProfanityWord } from '../../types';

export const bali: ProfanityWord[] = [
  {
    word: 'cicing',
    category: 'profanity',
    region: 'bali',
    severity: 0.6,
    aliases: ['cicying'],
    description: 'Literally means dog in Balinese',
    context: 'Common insult in Balinese language'
  }
];

export const baliWords = bali.map(item => item.word);
export default bali;
```

## Contribution Guidelines

1. **Word Validation**
   - Ensure the word is genuinely considered offensive in the specified region
   - Provide accurate metadata, especially severity and category
   - Add context comments if necessary

2. **Avoid Duplication**
   - Check existing word lists before adding new words
   - Use the base form of the word, with variations in `aliases`

3. **Categorization**
   - Carefully categorize words (sexual, insult, profanity, etc.)
   - Be precise about the word's nature and usage

## Testing and Building

Before submitting your contribution:

```bash
# Run tests
npm test

# Build the library
npm run build
```

## Commit Format

Use consistent commit message formats:
- `Add: Add word X from region Y`
- `Update: Improve metadata for word X`
- `Fix: Resolve bug in...`

## Commit and Push Changes

```bash
git add .
git commit -m "Add: Profanity words from Bali region"
git push origin add-new-profanity-words
```

## Creating a Pull Request

1. Push your changes to your forked repository
2. Open a Pull Request to the main repository
3. Provide a clear description of your changes

## Contact

For questions or discussions:
- Open an issue on GitHub
- Contact the project maintainers

## Thank You!

We appreciate your contribution to making the internet a more respectful place! 🙏