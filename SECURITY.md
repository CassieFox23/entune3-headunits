# Security

There's no code here, so there's nothing in this repo to exploit. Two kinds of problem still matter.

## Something personal in the repo

A VIN, a number plate, a person's name, a home address or anything else that identifies someone, in a page, a picture, a commit or a Discussions post. Use the private report form: this repository's **Security** tab, then **Report a vulnerability**. Only the maintainer can read it. Please don't post it in Discussions, where it would be seen again.

## A security flaw in a car or a head unit

Report it to the maker (Toyota, Pioneer, Panasonic or Denso), not here. This repo can't fix a car, and posting a working attack where anyone can read it could put other drivers at risk. Once a flaw is public and fixed, a Correction or Q&A post linking its write-up is welcome.

Where to send it, as far as a look on 25 Nov 2026 found. The sources are in [sources](docs/sources.md): Toyota's page under [Toyota pages](docs/sources.md#toyota-pages), the rest under [other pages](docs/sources.md#other-pages).

- **Toyota.** Toyota takes reports through HackerOne, at [hackerone.com/toyota](https://hackerone.com/toyota). The page, last updated on 27 June 2024, puts "Toyota or Lexus vehicles" in scope and says a report goes in through its Submit Report button. By "Toyota" it means Toyota Motor North America, Inc., and a report about a vehicle sold by another Toyota company is passed to that company. Among its limits, these matter for a head unit. A vehicle report needs a proof of concept. A vehicle flaw is left out if it needs "physical destruction or unauthorized modifications" or relates to "non-current vehicle software"; the page doesn't say what counts as non-current, so whether these 2018 to 2021 units are covered isn't known. Flaws beyond Toyota's control are left out as well, and the page doesn't say whether that takes in a unit a supplier built. Toyota keeps the say over what is in or out. And the reporter agrees not to tell a third party about the report, though Toyota says it will consider a request to disclose. A Toyota spokesperson pointed researchers to this page in a February 2023 news story.
- **Pioneer.** Its [product vulnerability report page](https://jpn.pioneer/ja/support/purpose/contact/psirt/) is in Japanese and English. It says "To report vulnerabilities in our products, please use the form below." and links a report form in each language. The English form's page came back without its fields, so what it asks wasn't read. The page doesn't say whether "our products" takes in the units Pioneer builds for a carmaker.
- **Panasonic.** The CVE Program's list of partners has an entry for [Panasonic Holdings Corporation](https://www.cve.org/PartnerInformation/ListofPartners/partner/Panasonic_Holdings_Corporation), read here from the list's data file because the page loads by script. It lists a contact address and a policy page, and gives the scope as "All products and services developed and/or sold by Panasonic Group companies." Whether the company that built these head units is in that group today wasn't checked. The policy page wasn't opened, and two other pages on Panasonic's holdings site refused an automated read.
- **Denso and Denso-Ten.** None found. Three web searches turned up no report page for either, and neither name is in the CVE Program's list. A security notice Denso-Ten posted on 2 October 2025, about another product, gives only a help address for that product. DENSO's main site wasn't looked through, because it refuses automated reads. The same flaw's entry on Japan Vulnerability Notes shows another road: its finder reported it to IPA, a Japanese agency that takes such reports, and JPCERT/CC took it to the company. IPA says its report forms are in Japanese only, and that the scheme covers "software products widely used in Japan", so it may not fit a unit sold in the US.

## What to expect

This is a hobby project kept by one person. A first reply usually comes within a week.
