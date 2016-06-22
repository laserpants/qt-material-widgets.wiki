Base class:

```cpp
// b.h
#ifndef B_H
#define B_H

#include <QWidget>
#include <QScopedPointer>

class BPrivate;

class B : public QWidget
{
    Q_OBJECT

public:
    explicit B(QWidget *parent = 0);
    ~B();

protected:
    typedef BPrivate *(* BPrivateFactory)(B *);

    B(BPrivateFactory factory, QWidget *parent = 0);

    const QScopedPointer<BPrivate> d_ptr;

private:
    Q_DISABLE_COPY(B)
    Q_DECLARE_PRIVATE(B)
};

#endif // B_H
```

```cpp
// b_p.h
#ifndef B_P_H
#define B_P_H

#include <QtGlobal>

class B;

class BPrivate
{
    Q_DISABLE_COPY(BPrivate)
    Q_DECLARE_PUBLIC(B)

public:
    BPrivate(B *q);
    virtual ~BPrivate();

    B *const q_ptr;
};

#endif // B_P_H
```

```cpp
// b.cpp
#include "b.h"
#include "b_p.h"
#include <QDebug>

BPrivate::BPrivate(B *q)
    : q_ptr(q)
{
    qDebug() << "BPrivate::BPrivate";
}

BPrivate::~BPrivate()
{
    qDebug() << "BPrivate::~BPrivate";
}

B::B(QWidget *parent)
    : QWidget(parent),
      d_ptr(new BPrivate(this))
{
    qDebug() << "B::B";
}

B::~B()
{
    qDebug() << "B::~B";
}

B::B(BPrivateFactory factory, QWidget *parent)
    : QWidget(parent),
      d_ptr(factory(this))
{
    qDebug() << "B::B (protected)";
}
```