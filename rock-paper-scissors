const getUserChoice = userInput => {
  userInput = userInput.toLowerCase();

if (userInput === 'rock' || userInput === 'paper' || userInput === 'scissors' ) { return userInput 
} else {
  console.log('Not valid input')
}
};

// console.log(getUserChoice('paper'));
// console.log(getUserChoice('papper'));

const getComputerChoice = () => {
 const randomNumber = Math.floor(Math.random() * 3);
 switch (randomNumber) {
  case 0:
    return 'rock';
  case 1:
    return 'paper';
  case 2:
    return 'scissors';
 }
};

// console.log(getComputerChoice())

const determineWinner = (getUserChoice, getComputerChoice) => {
  if (getUserChoice === getComputerChoice)
  { return "It's a tie!"}

  if (getUserChoice === 'rock') {
    if (getComputerChoice === 'paper') {
      return 'Sorry, computer won!';
    } else {
      return 'Congrats, you won!';
    }
  }

  if (getUserChoice === 'paper') {
    if (getComputerChoice === 'scissors') {
        return 'Sorry, computer won!';
      } else {
        return 'Congrats, you won!';
      }
  }

if (getUserChoice === 'scissors') {
    if (getComputerChoice === 'rock') {
        return 'Sorry, computer won!';
      } else {
        return 'Congrats, you won!';
      }
  }
};

// console.log(determineWinner('rock', 'scissors'))
// console.log(determineWinner('rock', 'paper'))
// console.log(determineWinner('rock', 'rock'))

const playGame = () => {
  const userChoice = getUserChoice('rock');
  const computerChoice = getComputerChoice();
  console.log('You threw: ' + userChoice);
  console.log('The computer threw: ' + computerChoice);
  console.log(determineWinner(userChoice, computerChoice));
};

playGame()

