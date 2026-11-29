**[Launch the Interactive ROI Calculator](https://mc-1290.github.io/ROI-calculator/)**

# AI Infrastructure ROI Calculator

## Project Overview

An AI-assisted financial decision-making tool designed to help cloud infrastructure operators evaluate GPU performance, operating costs, and potential profitability when adopting inference optimization technologies.

## The Problem

AI infrastructure companies face complex decisions when evaluating new technologies. Improvements in processing speed and efficiency do not necessarily translate into greater profitability, especially when additional service and infrastructure costs are involved.

I wanted to simplify this evaluation process by creating an accessible tool that translates technical specifications into financial outcomes.

## The Solution

I designed a three-stage workflow:

1. Configure: Enter GPU specifications, operating costs, utilization, throughput, and pricing assumptions.
2. Compare: Evaluate current infrastructure performance against an optimized scenario.
3. Evaluate: Calculate incremental revenue, additional operating costs, gross profit, and break-even pricing.

## Financial Methodology

The calculator uses the following calculations:

- Monthly GPU cost = GPU count × monthly operating hours × hourly GPU cost
- Monthly token volume = GPU count × operating hours × 3,600 × tokens per second per GPU × utilization
- Revenue = token volume in millions × selling price per million tokens
- Gross profit = revenue − modeled serving costs
- Incremental gross profit = optimized gross profit − baseline gross profit

The calculator allows users to explore both profitable and unprofitable scenarios rather than assuming that performance improvements always generate positive financial returns.

## How I used AI

I used generative AI to assist with research, financial modeling, interface design, and translating my original product concept into a functional web application.

One of my biggest takeaways was that AI is particularly useful for accelerating prototyping and simplifying technical workflows. However, AI-generated financial projections can contain inconsistencies, even when presented through a polished interface.

This reinforced the importance of human judgment, transparent assumptions, and mathematical validation when developing AI-assisted tools.

## Technologies

- HTML: Website structure
- CSS: Interface design
- JavaScript: Interactive calculations
- GitHub: Project hosting and version control
- Generative AI: Development assistance

## How to Use

Open index.html in a web browser, enter your infrastructure and financial assumptions, and select Calculate results.

No software installation is required.

## Limitations and Future Improvements

The calculator currently uses hypothetical inputs rather than live infrastructure data. It assumes that all modeled tokens are sold and does not include upfront hardware investments or integration expenses.

Future improvements could include:

- Sensitivity analysis
- Downloadable financial reports
- Workload-specific performance benchmarks
- Infrastructure pricing integrations
- Customer feedback and usability testing

## Disclaimer

This project is an illustrative financial modeling tool. Its assumptions do not represent verified company performance, pricing, or guaranteed financial returns.
