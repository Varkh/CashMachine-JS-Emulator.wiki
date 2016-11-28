### Public methods

#####pushCard(cardData)
Receive cardData; if receved object - switch core into state 'CARD_INSERTED', if 0 - back to state WAITING

#####enterChar(button)
Receive entered buttons value, in state CARD_INSERTED - wait 4 numeric simbols and after -
control buttons ('submit','clear','cancel'). 

On 'submit' - check pincode/expiration date, if ok - swith to state Enter_Sum, if card expired -  pushCard(0),generate ERROR_DATE and back to state WAITING, if wrong pin - generate ERROR_PIN, state still CARD_INSERTED.

On 'cancel' - if state CARD_INSERTED - pushCard(0), if state Enter_Sum - back to state CARD_INSERTED

On 'clear'-clear sum or pin (I will add later)

#####initCore(state, error)
Init core state with/without errors. Still public method for debugging only.
