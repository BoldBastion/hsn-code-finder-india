[Hsn Code Finder India](https://apify.com/akash9078/hsn-code-finder-india?fpr=data)

# HSN Code Finder for India - AI-Powered Search

Find the perfect HSN (Harmonized System of Nomenclature) codes for your products using advanced AI-powered semantic search. Simply describe your product and get accurate HSN codes instantly.

## What is HSN Code?

HSN code is a systematic classification of goods used for GST (Goods and Services Tax) in India. Every product must have a correct HSN code for GST compliance, invoicing, and tax filing. Our AI tool makes it easy to find the right code without searching through complex manuals.

## Features

✨ **Instant Results** - Get HSN codes in seconds with just a product description

🎯 **Highly Accurate** - Powered by AI semantic search that understands product meaning

🔍 **Smart Matching** - Finds the most relevant HSN codes using machine learning

📋 **Complete Details** - Provides HSN code with full product description

🌐 **Made for India** - Optimized for Indian GST compliance

## How to Use

Using the HSN Code Finder is incredibly simple:

### Input

Provide your product description:

```
{
  "itemDescription": "Electric motors and generators"
}
```

### Output

Get the matching HSN code with description:

```
{
  "hsnCode": "8501",
  "description": "Electric motors, generators and generating sets..."
}
```

## Why Use This Tool?

- **Save Time**: No need to manually search through thousands of HSN codes
- **Avoid Errors**: AI ensures you get accurate codes for proper GST filing
- **Easy Integration**: Simple API integration for your applications
- **GST Compliant**: All codes verified against official Indian GST schedules
- **Fast & Reliable**: Get results in under 2 seconds

## Common Use Cases

- E-commerce businesses listing products
- Invoice generation and GST billing
- Tax consultants helping clients
- Manufacturing companies classifying products
- Import/export documentation
- GST return filing and compliance

## Supported Products

Our database covers 950+ HSN codes across all major categories:

- Machinery and electrical equipment
- Textiles and clothing
- Food products and beverages
- Chemicals and pharmaceuticals
- Vehicles and transport equipment
- Metals and metal products
- And many more...

## Input Parameters

| Parameter | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `itemDescription` | string | Yes | - | Describe your product in simple words |
| `topK` | integer | No | 1 | Number of results (1-20) |

## Example Queries

| Product Description | HSN Code |
| --- | --- |
| Laptop computer | 8471 |
| Cotton t-shirts | 6109 |
| Electric motors | 8501 |
| Mobile phones | 8517 |
| Wheat flour | 1101 |

## Benefits for Your Business

✅ **GST Compliance**: Ensure correct HSN codes for all transactions

✅ **Faster Processing**: Speed up invoice generation and tax filing

✅ **Reduce Penalties**: Avoid GST notices due to incorrect codes

✅ **Better Organization**: Keep your product catalog properly classified

✅ **Easy Auditing**: Quick verification of HSN codes during tax audits

## Important Notes

- Results are based on official GST HSN schedules
- Always verify HSN codes for critical transactions
- For complex products, consult a tax professional
- Tool supports up to 1000 character queries

## Local Setup (NVIDIA + Pinecone)

1. Copy `.env.example` to `.env`
2. Set `PINECONE_API_KEY` and `NVIDIA_API_KEY`
3. Initialize the index: `npm run init:pinecone`
4. Place your HSN PDF files in the project root
5. Load vectors: `npm run load:data`
6. Run search: `npm start`

## Start Finding HSN Codes Today

Provide your product description and get instant semantic matches from your Pinecone index.