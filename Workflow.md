This page is meant to help define the workflow process the core team uses. Check out our [ZenHub Board](https://github.com/18F/web-design-standards/graphs/contributors#boards?notFullScreen=false&repos=35968578,37684909,64315743) to see our current workflow status and what we are currently working on across all 3 repos. 

For more information about our labeling system, head on over to our [label glossary](https://github.com/18F/web-design-standards/wiki/Label-glossary).

## Component Maturity Lifecycle
Components of the draft web design standards have a defined maturity lifecycle that lives outside, but is related to, the workflow of issues and pull requests. You can find the maturity lifecycle here - https://github.com/18F/web-design-standards/wiki/Component-Maturity-Scale. This maturity model is meant to describe how a component goes from inception through becoming an official component of the draft web design standards. 

## Issues
The table below outlines the steps and processes the core team takes when reviewing issues that have been submitted to the repo.

<table>
  <thead>
    <tr>
      <th scope="col" align="left">Phase</th>
      <th scope="col" align="left">Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th scope="row" align="left">Inbox</th>
      <td>Catch all for everything that is new. Next step is moving into the Backlog.</td>
    </tr>
    <tr>
      <th scope="row" align="left">Backlog</th>
      <td>
        <ul>
          <li>Add “[Status] Backlog”</li>
          <li>Add Type[s]</li>
          <li>Add Category/ies</li>
        </ul>
      </td>
    </tr>
    <tr>
      <th scope="row" align="left">Ready</th>
      <td>
        <ul>
          <li>Add “[Status] Accepted”</li>
          <li>Remove “[Status] Backlog”</li>
          <li>Add “[Status] Help wanted”</li>
          <li>Add Priority/ies</li>
          <li>Add any relevant milestones, relating back to user stories</li>
        </ul>
      </td>
    </tr>
    <tr>
      <th scope="row" align="left">In Progress</th>
      <td>
        <ul>
          <li>Add assignee; whomever is working on a solve for this issue. This could easily be a contributor who has submitted a pull request that solves to the issue.</li>
          <li>Add “[Status] In Progress”</li>
          <li>Remove “[Status] Accepted” and “[Status] Help wanted”</li>
        </ul>
      </td>
    </tr>
    <tr>
      <th scope="row" align="left">Review/QA</th>
      <td>
        <li>Pull request has been merged</li>
        <li>Test on staging site</li>
        <li>Add “[Status] Review needed”</li>
        <li>Remove “[Status] In progress”</li>
      </td>
    </tr>
    <tr>
    <tr>
      <th scope="row" align="left">Done</th>
      <td>Code has passed all automated tests, manual checks and content reviews from core team members. It has also been reviewed on staging for browser and device testing. Issue is closed.</td>
    </tr>
  </tbody>
</table>

## Pull requests
The table below outlines the steps and processes the core team takes when reviewing pull requests that have been submitted to the repo.

<table>
  <thead>
    <tr>
      <th scope="col" align="left">Phase</th>
      <th scope="col" align="left">Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th scope="row" align="left">Inbox</th>
      <td>Catch all for everything that is new. Next step is moving into the Backlog.</td>
    </tr>
    <tr>
      <th scope="row" align="left">Backlog</th>
      <td>
        <ul>
          <li>Add “[Status] Backlog”</li>
          <li>Add Type[s]</li>
        </ul>
      </td>
    </tr>
    <tr>
      <th scope="row" align="left">Ready</th>
      <td>
        <ul>
          <li>Add “[Status] Accepted”</li>
          <li>Add “[Status] Review needed”</li>
          <li>Remove “[Status] Backlog”</li>
        </ul>
      </td>
    </tr>
    <tr>
      <th scope="row" align="left">In Progress</th>
      <td>
        <ul>
          <li>Add assignee; person who is reviewing pull request</li>
          <li>Add “[Status] In Progress”*</li>
          <li>Remove “[Status] Accepted”</li>
          <li>Remove “[Status] Review needed”</li>
        </ul>
        * If the pull request is a “Work in Progress” (WIP) it will move into this column. Otherwise, skip this column and move directly to Review/QA.
      </td>
    </tr>
     <tr>
      <th scope="row" align="left">Review/QA</th>
      <td>
        <ul>
          <li>Add assignee; person who is reviewing pull request</li>
          <li>Add “[Status] Review needed”</li>
        </ul>
      </td>
    </tr>
    <tr>
      <th scope="row" align="left">Done</th>
      <td>Code has passed all automated tests, manual checks and content reviews from core team members. It has also been merged in to the staging branch.</td>
    </tr>
  </tbody>
</table>