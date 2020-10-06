Welcome to the dhs-oneapp wiki!

## Facts
- As of May 2020, NJ SNAP served about 700,000 New Jerseyans in 356,000 households
- The NJ online application currently supports English and Spanish, with many additional languages available in PDF/paper applications.
- Over 50% of applications are done by case workers. Unclear how many are done by/with community-based organizations.

## Quirks
- If an item is marked as required on a page, you must complete all required fields on the page in order to provide any information on that page. Completing any given page is not required, though, and you can skip around in the application. We need to consider how to indicate that something is required for completing an application and receiving benefits, but not required to submit the application. 

## Research notes
- Biggest concern is where people are in the larger process, since the online application is just one part of the process.
- There should be multiple options for contacting the county.
- Plain language, simple instructions is very well received.
- Preferred not creating accounts

## Systems
FAMIS
- mainframe manages eligibility
- there's a UAT database in mainframe for testing

OneTrac 
- created to centralize and fix federal SNAP application timeliness issues
- handles all case tracking and notice generations

UAP 
- created so folks don't have to learn FAMIS
- UI talks through screenscraping
- G-Link session in the back, batches it so it goes into FAMIS

## Federal guidance

USDA Food and Nutrition Service (FNS):
- [FNS SNAP Guidance Best Practices for Online SNAP Applications](https://fns-prod.azureedge.net/sites/default/files/snap/Best-Practices-for-Online-SNAP-Applications.pdf)


## Friends and prior art
### Design decisions
- [Design better forms](https://medium.com/nextux/design-better-forms-96fadca0f49c)
- [Wizards: Definition and Design Recommendations](https://www.nngroup.com/articles/wizards/)
- [Better Form Design: One Thing Per Page (Case Study)](https://www.smashingmagazine.com/2017/05/better-form-design-one-thing-per-page/)
- [One thing per page](https://designnotes.blog.gov.uk/2015/07/03/one-thing-per-page/)

### USDS
- [Mapping the applicant experience of benefit enrollment report](https://usds.github.io/benefits-enrollment-prototype/assets/discovery-findings-mapping-enrollment-Nov2016.pdf)
- [Benefits enrollment prototype](https://usds.github.io/benefits-enrollment-prototype/)
- Benefit enrollment [repo notes](https://github.com/usds/usds/tree/master/deep-dives/Archive/HHS-Eligibility) and [blog post](https://medium.com/the-u-s-digital-service/redesigning-the-journey-to-critical-benefits-for-americans-in-poverty-2ca068591f32#.226ppz9qs)

### Code for America
- [Safety Net Blueprint](https://www.codeforamerica.org/safetynetblueprint/)
- [SNAP stories and facts](https://snapstories.codeforamerica.org/)
- [Get CalFresh](https://www.getcalfresh.org/)
- [CalFresh guide for immigrants](https://www.getcalfresh.org/en/immigrants)
- [GetCalFresh background blog post](https://www.codeforamerica.org/news/california-launches-code-for-americas-getcalfresh-in-all-58-counties)
- [Michigan SNAP + Medicaid demo](https://demo.michiganbenefits.org/) and [repo](https://github.com/codeforamerica/michigan-benefits)
- [Integrated Benefits Initiative](https://www.codeforamerica.org/programs/integrated-benefits)
- [Bringing Social Safety Net Benefits Online](https://www.codeforamerica.org/features/bringing-social-safety-net-benefits-online/)
- [COVID-19’s Impact on the Social Safety Net](https://www.codeforamerica.org/news/covid-19s-impact-on-the-social-safety-net)

### 18F
- [SNAP eligibility checker](https://github.com/18F/snap-api-prototype)

### Also
- [Center on Budget & Policy Priorities: SNAP Online - A Review of State Government SNAP Websites](https://www.cbpp.org/research/food-assistance/snap-online-a-review-of-state-government-snap-websites)
- [NAVA Integrating Eligibility and Enrollment for Health and Human Services](https://www.navapbc.com/case-studies/integrating-eligibility-and-enrollment-for-health-and-human-services.html)
- [Beek Center: Technology, Data, and Design-Enabled Approaches for a More Responsive, Effective Social Safety Net](https://beeckcenter.georgetown.edu/wp-content/uploads/2020/07/SSN-Report-V4.pdf)
