```c++
// pch.h
#pragma once
#include <iostream>

// TimeKeeper.h
#pragma once

#include "pch.h"

class TimeKeeper
{
public:
	TimeKeeper();
	virtual ~TimeKeeper();

public:
	virtual TimeKeeper* getTimeKeeper() = 0;
};

// TimeKeeper.cpp
#include "TimeKeeper.h"


TimeKeeper::TimeKeeper()
{
	std::cout << "TimeKeeper constructor\n" << std::endl;
}

TimeKeeper::~TimeKeeper()
{
	std::cout << "TimeKeeper destructor\n" << std::endl;
}

// AtomicClock.h
#pragma once

#include "pch.h"
#include "TimeKeeper.h"
class AtomicClock :
	public TimeKeeper
{
public:
	AtomicClock();
	~AtomicClock();

public:
	TimeKeeper* getTimeKeeper();

};

// AtomicClock.cpp
#include "AtomicClock.h"

AtomicClock::AtomicClock()
{
	std::cout << "AtomicClock constructor\n" << std::endl;
}

AtomicClock::~AtomicClock()
{
	std::cout << "AtomicClock destructor\n" << std::endl;
}

TimeKeeper* AtomicClock::getTimeKeeper()
{
	return new AtomicClock;
}

// main.cpp
#pragma once

#include "pch.h"

#include "TimeKeeper.h"
#include "AtomicClock.h"

int main()
{

	AtomicClock ac;
	std::cout << "Hello World\n" << std::endl;
	TimeKeeper* ptk = ac.getTimeKeeper();


	delete ptk;
}