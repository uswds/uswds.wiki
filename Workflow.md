This page hopefully makes the USWDS workflow process more transparent. Check out the [USWDS roadmap](https://designsystem.digital.gov/about/product-roadmap/) to see our current priorities. To get into detail, [this view includes items from across the USWDS repositories](https://github.com/orgs/uswds/projects/13/views/1). 

<!-- TODO: Define labels used in these repositories -->

## Component Maturity Lifecycle
USWDS components and patterns have a [defined maturity lifecycle](https://designsystem.digital.gov/components/lifecycle/) that lives outside, but is related to, the workflow of issues and pull requests in GitHub. This maturity model describes how a component goes from concept to becoming an official USWDS component. 

You can discuss ideas or approaches in this repo's Discussions: [both officially](https://github.com/uswds/uswds/discussions/5764) in the [Proposals section](https://github.com/uswds/uswds/discussions/categories/proposals), and more [casually in other areas](https://github.com/uswds/uswds/discussions). Community creations that may not be ready for evaluation to become part of the system but might be helpful to others can be posted and discussed in the [Community Assets section](https://github.com/uswds/uswds/discussions/categories/community-assets). 

A current (**2026-era**) note: the lead of USWDS, [Anne](https://github.com/annepetersen) (hi! it's me :wave:), is the system's **only full-time federal employee**. While there are _many_ things that need work both in and related to USWDS, that limited staffing creates bottlenecks. 

**USWDS currently depends heavily on its open source community's work**. You can [learn more on the main USWDS site](https://designsystem.digital.gov/about/contribute/) and find out how you can contribute at USWDS's [COMMUNITY.md](https://github.com/uswds/uswds/blob/develop/COMMUNITY.md) and [CONTRIBUTING.md](https://github.com/uswds/uswds/blob/develop/CONTRIBUTING.md).

## Issues and Pull Requests
At a high level, [here's the priority order for USWDS work](https://github.com/uswds/uswds/wiki#uswds-basics). 

When reviewing issues and pull requests submitted to USWDS:

<table>
  <thead>
    <tr>
      <th scope="col" align="left">Phase</th>
      <th scope="col" align="left">Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th scope="row" align="left">Backlog</th>
      <td>
        <ul>
          <li>Add appropriate <a href="https://github.com/uswds/uswds/labels">Labels:</a></li>
          <li>Add <a href="https://github.com/orgs/uswds/projects/8/views/49">Status</a></li>
          <li>Add Type[s]</li>
          <li>Add Skill[s]</li>
          <li>Add Priority</li>
        </ul>
      </td>
    </tr>
    <tr>
      <th scope="row" align="left">In Progress</th>
      <td>
        <ul>
          <li>Add to a Milestone </li>
          <li>Add assignee; whoever's working on a solution for this issue. This could easily be a contributor who has submitted a pull request that solves the issue.</li>
          <li>Move to “In progress” status</li>
        </ul>
      </td>
    </tr>
    <tr>
      <th scope="row" align="left">Review/QA</th>
      <td>
       <ul>    
        <li>Assign reviewer</li>
        <li>Test on staging site</li>
        <li>Code must pass all automated tests, manual checks and content reviews, and be a <a href="https://github.com/uswds/uswds/blob/develop/CONTRIBUTING.md#setting-up-verified-commits">signed commit</a></li>
        <li>Reviewer asks for changes and sends back to assignee, or approves</li>
        <li>Reviewer changes Status to Initial Fed Review or Fed Final Review</li>
        <li>GSA-internal federal staff completes final review and approval</li>
        <li>Merge pull request, delete branch</li>
        <li>Move to “Done”</li>
       </ul>
      </td>
    </tr>
    <tr>
    <tr>
      <th scope="row" align="left">Done</th>
      <td>Code has passed all automated tests, manual checks and content reviews, and has also been reviewed on staging for browser and device testing. Issue is closed.</td>
    </tr>
  </tbody>
</table>

For more information about our process, please read the [contributing guidelines.](https://github.com/uswds/uswds/blob/develop/CONTRIBUTING.md)