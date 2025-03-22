## About Expertiza

Expertiza is an open source project based on Ruby on Rails framework. Expertiza allows instructors to create new assignments and customize new or existing assignments. It also allows instructors to create a list of topics that students can sign up for. Students can form teams in Expertiza to work on various projects and assignments. Students can also peer review other students' submissions. Expertiza supports submission across various document types, including URLs and wiki pages.

## Problem Statement

The following tasks were accomplished in this project:

* Migrated from the deprecated `TeamsUser` model to the new `TeamsParticipant` model
* Updated all model and controller tests to use the new model structure
* Improved code clarity by updating variable and parameter names
* Ensured backward compatibility while transitioning to the new model
* Added comprehensive test coverage for the new model structure
* Fixed various issues related to team member access and file submissions
* Enhanced error handling and edge case coverage

## About TeamsParticipant Model

The `TeamsParticipant` model manages the relationship between teams and participants in Expertiza. This model replaces the older `TeamsUser` model to provide a more structured way of handling team memberships. The key differences are:

* Direct association with participants instead of users
* Better separation of concerns between team membership and user management
* Improved data integrity through proper relationships
* More efficient querying of team memberships
* Better handling of team member duties and roles
* Enhanced error handling and validation

## Current Implementation

### Functionality

* Team membership management through `TeamsParticipant`
* Participant-based team operations
* Support for both assignment and course teams
* Integration with existing team functionality
* Improved file submission handling
* Better error handling and user feedback
* Comprehensive edge case handling

### Drawbacks and Solutions

* **Problem 1**: The `TeamsUser` model was tightly coupled with user management
  * **Solution**: Created `TeamsParticipant` model that focuses on participant relationships
  * **Benefit**: Better separation of concerns and improved maintainability

* **Problem 2**: Inconsistent team member access across different parts of the application
  * **Solution**: Standardized team member access through `TeamsParticipant`
  * **Benefit**: Consistent behavior and reduced code duplication

* **Problem 3**: Limited flexibility in team management
  * **Solution**: Enhanced team operations through the new model structure
  * **Benefit**: More flexible and extensible team management

* **Problem 4**: Issues with file submissions and team member validation
  * **Solution**: Updated file handling logic and added proper validations
  * **Benefit**: More reliable file submissions and better error handling

* **Problem 5**: Insufficient error handling and edge case coverage
  * **Solution**: Added comprehensive test coverage and error handling
  * **Benefit**: More robust application with better user feedback

## New Implementation

### Model Changes

1. Created new `TeamsParticipant` model with:
   ```ruby
   class TeamsParticipant < ApplicationRecord
     belongs_to :team
     belongs_to :participant
     validates :team_id, presence: true
     validates :participant_id, presence: true
   end
   ```

2. Updated team-related methods to use the new model:
   ```ruby
   def add_member(participant)
     TeamsParticipant.create(team_id: id, participant_id: participant.id)
   end
   ```

3. Added proper scopes for efficient querying:
   ```ruby
   scope :by_team_id, ->(team_id) { where(team_id: team_id) }
   scope :by_participant_id, ->(participant_id) { where(participant_id: participant_id) }
   ```

4. Enhanced error handling:
   ```ruby
   def add_member_to_invited_team(inviter_user_id, invited_user_id, assignment_id)
     begin
       inviter_participant = AssignmentParticipant.find_by(user_id: inviter_user_id, parent_id: assignment_id)
       invited_participant = AssignmentParticipant.find_by(user_id: invited_user_id, parent_id: assignment_id)
       return false unless inviter_participant && invited_participant

       inviter_team = find_by(participant_id: inviter_participant.id)&.team
       return false unless inviter_team

       create(team_id: inviter_team.id, participant_id: invited_participant.id)
       true
     rescue => e
       Rails.logger.error "Error adding member to team: #{e.message}"
       false
     end
   end
   ```

### Controller Updates

1. Renamed `TeamsUsersController` to `TeamsParticipantsController`
2. Updated all team-related actions to use the new model
3. Added proper authorization checks
4. Improved error handling
5. Enhanced file submission handling
6. Added proper nil checks and validations
7. Added comprehensive error messages

### View Updates

1. Updated views to handle nil cases properly
2. Improved error messages and user feedback
3. Enhanced file submission interface
4. Added proper validation feedback
5. Improved team member display
6. Added error state handling
7. Enhanced user feedback for edge cases

### Database Changes

1. Created migration to rename tables
2. Added proper foreign key constraints
3. Created necessary indexes
4. Updated participant score views
5. Ensured data integrity
6. Added proper validations
7. Added error handling triggers

## Test Updates

1. Updated model specs with comprehensive edge case coverage:
   * `spec/models/team_spec.rb`
   * `spec/models/course_team_spec.rb`
   * `spec/models/assignment_team_spec.rb`
   * `spec/models/assignment_participant_spec.rb`
   * `spec/models/invitation_spec.rb`
   * `spec/models/review_response_map_spec.rb`
   * `spec/models/participant_spec.rb`
   * `spec/models/tag_prompt_deployment_spec.rb`
   * `spec/models/teams_participant_spec.rb`
   * `spec/models/signed_up_team_spec.rb`

2. Added edge case test coverage:
   * Nil parameter handling
   * Invalid ID handling
   * Failed operation handling
   * Empty result handling
   * Invalid state handling
   * Missing association handling
   * Capacity limit handling
   * Permission issue handling

3. Updated controller specs with error handling:
   * `spec/controllers/teams_participants_controller_spec.rb`
   * `spec/controllers/assessment360_controller_spec.rb`
   * `spec/controllers/grades_controller_spec.rb`
   * `spec/controllers/invitations_controller_spec.rb`
   * `spec/controllers/lottery_controller_spec.rb`
   * `spec/controllers/pair_programming_controller_spec.rb`
   * `spec/controllers/users_controller_spec.rb`
   * `spec/controllers/suggestion_controller_spec.rb`
   * `spec/controllers/student_teams_controller_spec.rb`
   * `spec/controllers/sign_up_sheet_controller_spec.rb`
   * `spec/controllers/review_mapping_controller_spec.rb`

## Recent Fixes

1. Fixed `NoMethodError` in `Response#view`:
   * Added proper nil checks in views
   * Updated file handling logic
   * Improved error messages
   * Added edge case handling

2. Fixed `undefined method 'team'` errors:
   * Updated team association methods
   * Added proper nil checks
   * Improved error handling
   * Added comprehensive test coverage

3. Fixed file submission issues:
   * Updated file path handling
   * Improved team member validation
   * Enhanced error messages
   * Added edge case handling

4. Fixed participant score view issues:
   * Updated view queries
   * Improved data integrity
   * Added proper validations
   * Enhanced error handling

5. Added comprehensive edge case handling:
   * Nil parameter validation
   * Invalid ID handling
   * Failed operation handling
   * Empty result handling
   * Invalid state handling
   * Missing association handling
   * Capacity limit handling
   * Permission issue handling

## Code Improvements

1. **Better Model Structure**
   * Clear separation between teams and participants
   * Improved data integrity
   * More efficient queries
   * Better error handling
   * Comprehensive edge case handling

2. **Enhanced Testing**
   * Comprehensive test coverage
   * Better test organization
   * Improved test readability
   * More efficient test execution
   * Edge case test coverage
   * Error handling test coverage

3. **Improved Maintainability**
   * Consistent code style
   * Better documentation
   * Clearer method names
   * Better error handling
   * Comprehensive edge case handling
   * Enhanced user feedback

## Automated Testing using RSPEC

The project includes comprehensive RSPEC tests for all updated components. The tests use:
* Mocking and stubbing for isolated testing
* Shared contexts for common test scenarios
* Clear test descriptions
* Proper test organization
* Better error handling
* Edge case coverage
* Error state testing

To run the tests:
```bash
rspec spec
```

## Testing from UI

The following test cases can be verified from the UI:

1. Team Creation
   * Create a new team
   * Add members to the team
   * Verify team member access
   * Test file submissions
   * Verify error handling
   * Test edge cases

2. Team Management
   * Remove team members
   * Update team details
   * View team information
   * Manage team duties
   * Handle error cases
   * Test edge cases

3. Participant Integration
   * Verify participant-team relationships
   * Check participant access
   * Test team operations
   * Validate file submissions
   * Test error handling
   * Verify edge cases

4. Error Handling
   * Test nil participant cases
   * Verify error messages
   * Check validation feedback
   * Test file submission errors
   * Verify edge case handling
   * Test error recovery

## AI Tools Used for Code Refactoring

### Cursor IDE

Cursor is an AI-powered code editor that played a crucial role in this project's code refactoring process. The following features were particularly helpful:

1. **Code Analysis and Understanding**
   * Semantic code search across the entire codebase
   * Intelligent code navigation and context understanding
   * Automated code structure analysis
   * Smart code completion and suggestions

2. **Refactoring Assistance**
   * Automated code refactoring suggestions
   * Intelligent method renaming and restructuring
   * Smart code organization and formatting
   * Automated dependency management

3. **Testing Support**
   * Automated test generation
   * Test coverage analysis
   * Edge case identification
   * Error handling suggestions

4. **Documentation Help**
   * Automated documentation generation
   * Code comment suggestions
   * API documentation updates
   * Wiki content organization

5. **Quality Improvements**
   * Code quality analysis
   * Best practice suggestions
   * Performance optimization recommendations
   * Security vulnerability detection

6. **Collaboration Features**
   * AI-assisted code review
   * Automated conflict resolution
   * Smart merge suggestions
   * Code consistency checks

The use of Cursor significantly improved the efficiency and quality of the code refactoring process, particularly in:
* Understanding complex code relationships
* Identifying potential issues and edge cases
* Generating comprehensive test coverage
* Maintaining code consistency
* Improving code documentation
* Ensuring best practices