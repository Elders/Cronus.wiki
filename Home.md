[Sample Application](wiki#sample-application)
# Introduction
# Technical Overview
<script src="https://gist.github.com/mynkow/6914945.js"></script>
# Commons
## Bounded Context
## Aggregates
Your aggregates have to be split into two general pieces. The main piece is where the aggregate accepts commands and the second piece is where you store the result of the commands (the state).
Your aggregates have to implement this interface. There is a base class _AggregateRoot<ST>_ which provides basic implementation. Here _ST_ is the type of your [aggregate state class](wiki#iaggregaterootstate).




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
#Sample Application