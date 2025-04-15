# ID-Profanity-Filter Wiki

## Sidebar

- **🏠 [[Home](https://github.com/SideeID/id-profanity-filter/wiki/Home/_edit#overview)](#overview)**
- **📦 Getting Started**
  - [[Installation](https://github.com/SideeID/id-profanity-filter/wiki/Home/_edit#installation)](#installation)
  - [[Basic Usage](https://github.com/SideeID/id-profanity-filter/wiki/Home/_edit#basic-usage)](#basic-usage)
- **⚙️ Configuration**
  - [[Advanced Configuration](https://github.com/SideeID/id-profanity-filter/wiki/Home/_edit#advanced-configuration)](#advanced-configuration)
  - [[Presets](https://github.com/SideeID/id-profanity-filter/wiki/Home/_edit#presets)](#presets)
- **📚 API**
  - [[API Reference](https://github.com/SideeID/id-profanity-filter/wiki/Home/_edit#api-reference)](#api-reference)
  - [[Methods Overview](https://github.com/SideeID/id-profanity-filter/wiki/Home/_edit#main-methods)](#main-methods)
- **🌍 Language Support**
  - [[Regional Support](https://github.com/SideeID/id-profanity-filter/wiki/Home/_edit#regional-support)](#regional-support)
  - [[Word Categories](https://github.com/SideeID/id-profanity-filter/wiki/Home/_edit#categories)](#categories)
- **🤝 Community**
  - [[Contributing](https://github.com/SideeID/id-profanity-filter/wiki/Home/_edit#contributing)](#contributing)
  - [[Support](https://github.com/SideeID/id-profanity-filter/wiki/Home/_edit#support)](#support)
- **📄 [[License](https://github.com/SideeID/id-profanity-filter/wiki/Home/_edit#license)](#license)**

## Table of Contents
1. [[Overview](https://github.com/SideeID/id-profanity-filter/wiki/Home/_edit#overview)](#overview)
2. [[Installation](https://github.com/SideeID/id-profanity-filter/wiki/Home/_edit#installation)](#installation)
3. [[Basic Usage](https://github.com/SideeID/id-profanity-filter/wiki/Home/_edit#basic-usage)](#basic-usage)
4. [[Advanced Configuration](https://github.com/SideeID/id-profanity-filter/wiki/Home/_edit#advanced-configuration)](#advanced-configuration)
5. [[API Reference](https://github.com/SideeID/id-profanity-filter/wiki/Home/_edit#api-reference)](#api-reference)
6. [[Presets](https://github.com/SideeID/id-profanity-filter/wiki/Home/_edit#presets)](#presets)
7. [[Regional Support](https://github.com/SideeID/id-profanity-filter/wiki/Home/_edit#regional-support)](#regional-support)
8. [[Categories](https://github.com/SideeID/id-profanity-filter/wiki/Home/_edit#categories)](#categories)
9. [[Contributing](https://github.com/SideeID/id-profanity-filter/wiki/Home/_edit#contributing)](#contributing)
10. [[License](https://github.com/SideeID/id-profanity-filter/wiki/Home/_edit#license)](#license)

## Overview

ID-Profanity-Filter is a comprehensive JavaScript/TypeScript library designed to detect, censor, and analyze profane words in Indonesian and regional languages. The library provides advanced features for content moderation and text filtering.

## Key Features

- 🔍 **Profanity Detection**: Identifies offensive words in Indonesian text
- ⚠️ **Content Analysis**: Analyzes severity and categories of profane words
- 🔒 **Censorship**: Offers customizable word censoring options
- 🗺️ **Regional Language Support**: Covers words from various Indonesian regions
- 🧠 **Smart Detection**: Identifies spelling variations, split words, and word similarities
- 🔠 **Levenshtein Detection**: Detects modified or obfuscated profane words
- 🛡️ **Presets**: Ready-to-use filter presets
- 🔧 **Customization**: Options to add whitelist and custom word lists

## Installation

Install the library using your preferred package manager:

```bash
npm install @sideid/id-profanity-filter
# or
yarn add @sideid/id-profanity-filter
# or
pnpm add @sideid/id-profanity-filter
```

## Basic Usage

### Initializing the Filter

```typescript
import IDProfanityFilter from '@sideid/id-profanity-filter';

// Create a filter instance
const filter = new IDProfanityFilter();

// Check for profanity
const text = 'Dasar anjing kamu, jangan banyak bacot!';
const hasProfanity = filter.isProfane(text);
console.log(hasProfanity); // Output: true

// Filter profane words
const result = filter.filter(text);
console.log(result.filtered); 
// Output: "Dasar ***** kamu, jangan banyak *****!"
```

## Advanced Configuration

### Customizing Filter Options

```typescript
const filter = new IDProfanityFilter({
  replaceWith: '#',
  fullWordCensor: false,
  detectLeetSpeak: true,
  categories: ['sexual', 'slur'],
  regions: ['jawa', 'general'],
  severityThreshold: 0.7,
  
  // Advanced options
  useRandomGrawlix: true,
  keepFirstAndLast: true,
  indonesianVariation: true,
  detectSimilarity: true,
  detectSplit: true,
  useLevenshtein: true
});
```

## API Reference

### Main Methods

- `filter(text: string)`: Censors profane words
- `isProfane(text: string)`: Checks if text contains profanity
- `analyze(text: string)`: Provides detailed analysis of profane content
- `batchAnalyze(texts: string[])`: Analyzes multiple texts
- `analyzeBySentence(text: string)`: Analyzes text by sentence
- `analyzeWithContext(text: string)`: Analyzes text with surrounding context

## Presets

### Filter Presets
- **strict**: Most rigorous filtering
- **moderate**: Medium-level filtering
- **light**: Minimal filtering
- **childSafe**: Extremely strict filtering

### Category Presets
- **sexual**: Sexual content
- **insults**: Insulting words
- **profanity**: General profanity

### Regional Presets
- **general**: General Indonesian words
- **jawa**: Javanese words
- **sunda**: Sundanese words
- **betawi**: Betawi words
- **batak**: Batak words

## Regional Support

The library supports profane words from various Indonesian regions:
- 🇮🇩 General Indonesian
- 🏝️ Javanese
- 🏞️ Sundanese
- 🏙️ Betawi
- 🌋 Batak

## Categories

Words are categorized into:
- `sexual`: Sexual content
- `insult`: Insulting words
- `profanity`: General profanity
- `slur`: Derogatory terms
- `drugs`: Drug-related terms
- `disgusting`: Offensive words
- `blasphemy`: Religious insults

## Contributing

We welcome contributions! To contribute:
1. Fork the repository
2. Create a new branch
3. Make your changes
4. Submit a pull request

### Adding New Words

To add a new word to the database, create a pull request with changes in `src/constants/categories/` or `src/constants/regions/`:

```json
{
  "word": "profane_word",
  "category": "insult",
  "region": "general",
  "severity": 0.7,
  "aliases": ["variations"],
  "description": "Word explanation",
  "context": "Usage context"
}
```

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

## Support

For questions, issues, or suggestions, please open an issue in the GitHub repository.