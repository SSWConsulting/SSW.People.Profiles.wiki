SSW People shows a list of skills on each profile. These come from CRM.

Previously, skills were in a JSON file and people had free reign of what skills to add and show on their profile.   
This caused some issues. (e.g. Irrelevant skills like 'Musician').  
More info - https://github.com/SSWConsulting/SSW.People/issues/496#issuecomment-1657304448

Now skills are in a more structured format in CRM with some quality control.

### All skills must be related to a Consulting page 
e.g. the skill [Next.js](https://ssw.crm6.dynamics.com/main.aspx?appid=05daa2a9-8768-446e-b9d3-580c8a6f9b8b&pagetype=entityrecord&etn=ssw_consultingserviceskill&id=07794b9c-4778-ee11-8179-6045bd3df60a) is related to the [Web Applications Consulting Page](https://ssw.crm6.dynamics.com/main.aspx?appid=05daa2a9-8768-446e-b9d3-580c8a6f9b8b&pagetype=entityrecord&etn=ssw_consultingservice&id=032d345f-e546-ee11-be6f-6045bd3df443)  
This is to ensure the skills are related to a service we offer.

When adding new skills
1. Go to [CRM | Skills](https://ssw.crm6.dynamics.com/main.aspx?appid=05daa2a9-8768-446e-b9d3-580c8a6f9b8b&pagetype=entitylist&etn=ssw_skill&viewid=d1ef6de0-fbaf-4ee1-bb64-ff31c579e892&viewType=1039)
1. Check if your new skill already exists
1. Ensure SSW offers a related service by looking at our [services page](https://www.ssw.com.au/consulting)
1. If there is one, call a [Consulting Service Master](https://ssw.crm6.dynamics.com/main.aspx?appid=ceb1e6d5-a0f3-ed11-8849-002248188bd5&pagetype=entityrecord&etn=ssw_responsibility&id=6e5f9560-bb52-ee11-be6f-6045bd3df5b0&lid=1729503215264) to get approval
1. Once approved, go back to [CRM | Skills](https://ssw.crm6.dynamics.com/main.aspx?appid=05daa2a9-8768-446e-b9d3-580c8a6f9b8b&pagetype=entitylist&etn=ssw_skill&viewid=d1ef6de0-fbaf-4ee1-bb64-ff31c579e892&viewType=1039)
1. Press `+ New` and fill out the details
1. Add the new skill to your profile
✅ Done

```mermaid
erDiagram
    ConsultingService {
        string name
        string webpage "SSW Website consulting page URL" 
        bool status "published | draft"
        string approvedBy "Must be a Consulting Service Master"
        string owner "Person responsible for maintenance"
    }

    Skill {
        string name
        string marketingPage "Consulting page link"
        bool status "published | draft"
        string approvedBy "Must be a Consulting Service Master"
    }

    ConsultingServiceSkill {
        Skill Skill "References a Skill"
        ConsultingService ConsultingService "References a ConsultingService"
        string owner "Person in charge of maintaining"
    }

    ConsultingService ||--o{ ConsultingServiceSkill : contains
    Skill ||--o{ ConsultingServiceSkill : has
```
**Figure: Skils ER diagram**
