# Oxford 3000 Words Scraper

A Python project to scrape and organize the Oxford 3000/5000 word list from Oxford Learner's Dictionaries, including definitions, examples, phonetics, and audio pronunciations.

## Features

- 🔍 **Web Scraping**: Extracts word data from Oxford Learner's Dictionaries
- 🎵 **Audio Downloads**: Downloads both UK and US pronunciation audio files
- 📝 **Comprehensive Data**: Captures word definitions, examples, phonetics, and part of speech
- 📊 **Data Organization**: Separates words alphabetically and identifies duplicates
- 💾 **SQL Export**: Converts JSON data to SQL INSERT statements

## Project Structure

```
.
├── oxford_3000_words.ipynb    # Main scraping notebook
├── seperate_data.ipynb        # Data organization and analysis
├── only_word.ipynb            # Word and POS extraction
├── requirements.txt           # Python dependencies
├── data1.json                 # Raw scraped data
├── word_pos_list.json        # Extracted word-POS pairs
├── insert_words.sql          # SQL insert statements
├── duplicate_words.json      # Words appearing ≥2 times
└── data1/                    # Alphabetically separated data
    ├── a.json
    ├── b.json
    └── ...
```

## Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd <project-directory>
```

2. Create a virtual environment (recommended):
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. Install dependencies:
```bash
pip install -r requirements.txt
```

## Usage

### 1. Scrape Oxford 3000 Words

Run the `oxford_3000_words.ipynb` notebook to:
- Scrape word data from Oxford Learner's Dictionaries
- Download UK and US pronunciation audio files
- Save data to `data1.json`

```python
# The notebook will automatically:
# 1. Open Chrome browser
# 2. Navigate to Oxford wordlists
# 3. Extract word details, phonetics, and definitions
# 4. Download audio files to audio/ directory
# 5. Save all data to JSON
```

### 2. Organize and Analyze Data

Run the `seperate_data.ipynb` notebook to:
- Identify duplicate words (appearing ≥2 times)
- Separate words alphabetically into individual files
- Generate statistics

```python
# Output:
# - duplicate_words.json: 731 words appearing multiple times
# - data1/[a-z].json: Alphabetically organized words
# - Total words: 3805
```

### 3. Export to SQL

Run the `only_word.ipynb` notebook to:
- Extract word and part-of-speech pairs
- Generate SQL INSERT statements

```python
# Output:
# - word_pos_list.json: 5943 word-POS pairs
# - insert_words.sql: Ready-to-use SQL statements
```

## Data Structure

### Word Entry Format
```json
{
  "word": "example",
  "level": "A1",
  "pos": "noun",
  "us_audio": "example_us.mp3",
  "uk_audio": "example_uk.mp3",
  "us_phonetic": "/ɪɡˈzæmpl/",
  "uk_phonetic": "/ɪɡˈzɑːmpl/",
  "senses": [
    {
      "sense_index": 1,
      "definition": "a thing that is typical of or represents a particular group",
      "examples": [
        "This is a good example of the artist's early work."
      ]
    }
  ]
}
```

### SQL Table Schema
```sql
CREATE TABLE words (
    id INT AUTO_INCREMENT PRIMARY KEY,
    word VARCHAR(255),
    pos VARCHAR(100)
);
```

## Dependencies

- `selenium` - Browser automation for web scraping
- `beautifulsoup4` - HTML parsing
- `lxml` - XML/HTML processing
- `requests` - HTTP library for downloading files

## Statistics

- **Total words scraped**: 3,805
- **Word-POS pairs**: 5,943
- **Duplicate words**: 731 (appearing ≥2 times)
- **CEFR Levels**: A1, A2, B1, B2, C1

## Notes

- Audio files are downloaded to the `audio/` directory
- The scraper includes retry logic and rate limiting to avoid overwhelming the server
- Chrome WebDriver is required for Selenium (automatically managed by newer versions)

## Contributing

Feel free to submit issues and enhancement requests!

## License

This project is for educational purposes only. Please respect Oxford Learner's Dictionaries' terms of service.

## Acknowledgments

- Data source: [Oxford Learner's Dictionaries](https://www.oxfordlearnersdictionaries.com/)
- Oxford 3000 and Oxford 5000 word lists