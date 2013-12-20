[Sample Application](wiki#sample-application)
# Introduction
# Technical Overview
<script src="https://gist.github.com/mynkow/6914945.js"></script>
# Commons
## Bounded Context
## Aggregates
Your aggregates have to be split into two general pieces. The main piece is where the aggregate accepts commands and the second piece is where you store the result of the commands (the state).
Your aggregates have to implement `IAggregateRoot` interface. There is a base class `AggregateRoot<ST>` which provides basic implementation. Here `<ST>` is the type of your [aggregate state class](wiki#iaggregaterootstate).  

    public sealed class User : AggregateRoot<UserState>
    {
        User() { }

        public User(UserId userId, string email)
        {
            var evnt = new NewUserRegistered(userId, email);
            state = new UserState();
            Apply(evnt);
        }

        public void ChangeEmail(string oldEmail, string newEmail)
        {
            //  Checks
            var @event = new UserEmailChanged(state.Id, oldEmail, newEmail);
            Apply(@event);
        }
    }
## Commanding
## Eventing
## Ports
## Projections
# Classes and interfaces you need to know
## IAggregateRoot
# Conventions and Rules
## Recommended way to structure your solution
* Define your bounded contexts
* One project for AggregateRoots, AggregateRootStates and AggregateAppServices
* One project for Events  

## Each AggregateRoot:
* has to implement the `IAggregateRoot` interface or the `AggregateRoot<ST>` base class
* has to have a private parameterless constructor 
* has to have a corresponding `IAggregateRootState` class
* has to have a corresponding `IAggregateRootId` class  

#Sample Application